########################
# Stage 1: build torch wheel (ABI=1)
########################
FROM nvidia/cuda:12.1.1-devel-ubuntu20.04 AS torchbuild
SHELL ["bash", "-lc"]
ENV DEBIAN_FRONTEND=noninteractive

# system deps for building torch
RUN apt-get update && apt-get install -y --no-install-recommends \
    git ca-certificates curl \
    build-essential cmake ninja-build \
    python3.9 python3.9-dev python3.9-venv \
    libopenblas-dev libomp-dev \
    && rm -rf /var/lib/apt/lists/*

# python venv
RUN python3.9 -m venv /opt/venv \
    && /opt/venv/bin/pip install --no-cache-dir -U pip setuptools wheel

# ---- ABI=1 + CUDA build options ----
ENV PATH=/opt/venv/bin:$PATH \
    USE_CUDA=1 \
    TORCH_CUDA_ARCH_LIST="8.9" \
    _GLIBCXX_USE_CXX11_ABI=1 \
    CFLAGS="-D_GLIBCXX_USE_CXX11_ABI=1" \
    CXXFLAGS="-D_GLIBCXX_USE_CXX11_ABI=1" \
    CMAKE_ARGS="-DGLIBCXX_USE_CXX11_ABI=1"

# get torch source and build torch
WORKDIR /opt
RUN git clone --recursive https://github.com/pytorch/pytorch.git \
    && cd /opt/pytorch \
    && git checkout v2.1.2 \
    && git submodule sync --recursive \
    && git submodule update --init --recursive \
    && pip install -r requirements.txt \
    && python -m pip install --no-cache-dir "cmake==3.24.3" "numpy==1.26.4" \
    && python setup.py install \
    && rm -rf /opt/pytorch /root/.cache/pip

########################
# Stage 2: build GS-LIVM
########################
FROM ubuntu:20.04 AS build
SHELL ["/bin/bash", "-lc"]

ENV DEBIAN_FRONTEND=noninteractive \
    TZ=Etc/UTC

# Core system utilities
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates curl wget bzip2 git \
    pkg-config build-essential cmake \
    libeigen3-dev libgl1-mesa-dev libglib2.0-0 \
    libxrender1 libxcursor1 libxrandr2 \
    libx11-6 libxext6 libxi6 \
    && rm -rf /var/lib/apt/lists/*

# Micromamba + conda environment for ROS, CUDA, Torch, and dependencies
ARG MAMBA_ROOT_PREFIX=/opt/conda
ENV MAMBA_ROOT_PREFIX=${MAMBA_ROOT_PREFIX} \
    PATH=${MAMBA_ROOT_PREFIX}/bin:${PATH} \
    CONDA_OVERRIDE_CUDA=12.1 \
    MAMBA_NO_LOW_SPEED_LIMIT=1 \
    TORCH_CUDA_ARCH_LIST="8.9"

RUN curl -L "https://micro.mamba.pm/api/micromamba/linux-64/latest" \
    | tar -xvj -C /usr/local/bin --strip-components=1 bin/micromamba
# Provide shell hooks so `conda activate` works without shell init
RUN micromamba shell hook -s bash > /etc/profile.d/mamba.sh \
    && mkdir -p ${MAMBA_ROOT_PREFIX}/etc/profile.d \
    && micromamba shell hook -s bash > ${MAMBA_ROOT_PREFIX}/etc/profile.d/conda.sh
    
# Create env following README steps: python, ROS, torch, then extra pkgs
RUN --mount=type=cache,target=${MAMBA_ROOT_PREFIX}/pkgs \
    micromamba create -y -n gslivm python=3.9 \
    && micromamba install -y -n gslivm ros-noetic-desktop-full -c robostack -c conda-forge \
    && micromamba clean -a -y

ENV PATH=${MAMBA_ROOT_PREFIX}/envs/gslivm/bin:${PATH} \
    CPLUS_INCLUDE_PATH=${MAMBA_ROOT_PREFIX}/envs/gslivm/include \
    C_INCLUDE_PATH=${MAMBA_ROOT_PREFIX}/envs/gslivm/include \
    LIBRARY_PATH=${MAMBA_ROOT_PREFIX}/envs/gslivm/lib \
    LD_LIBRARY_PATH=${MAMBA_ROOT_PREFIX}/envs/gslivm/lib \
    CONDA_DEFAULT_ENV=gslivm

# Build and install Sophus (headers) into the conda env using newer cmake from env
RUN micromamba run -n gslivm bash -lc "\
    git clone --depth=1 https://github.com/strasdat/Sophus.git /tmp/Sophus && \
    cd /tmp/Sophus && \
    cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_SOPHUS_TESTS=OFF -DBUILD_PYTHON_BINDINGS=OFF -DCMAKE_INSTALL_PREFIX=${MAMBA_ROOT_PREFIX}/envs/gslivm . && \
    cmake --build . --target install -j\"$(nproc)\"" \
    && rm -rf /tmp/Sophus

RUN micromamba run -n gslivm bash -lc "\
    git clone https://github.com/Livox-SDK/Livox-SDK2 /tmp/Livox-SDK2 && \
    cd /tmp/Livox-SDK2 && mkdir build && cd build && \
    cmake -DCMAKE_INSTALL_PREFIX=${MAMBA_ROOT_PREFIX}/envs/gslivm .. && \
    make -j60 && make install" && \
    cp /tmp/Livox-SDK2/build/sdk_core/liblivox_lidar_sdk_shared.so \
        /opt/conda/envs/gslivm/lib && \
    rm -rf /tmp/Livox-SDK2

WORKDIR /workspace/catkin_ws/src

RUN micromamba run -n gslivm bash -lc "\
    git clone https://github.com/Livox-SDK/livox_ros_driver2 && \
    cd livox_ros_driver2 && \
    cp -f package_ROS1.xml package.xml && \
    cd /workspace/catkin_ws && \
    catkin_make -DROS_EDITION=ROS1" && \
    cp -r /workspace/catkin_ws/devel/include/livox_ros_driver2 \
        /opt/conda/envs/gslivm/include/livox_ros_driver2 && \
    rm -rf /workspace/catkin_ws/src/livox_ros_driver2

# COPY torch wheel from build stage and install into runtime env
COPY --from=torchbuild /opt/venv/lib/python3.9/site-packages/torch ${MAMBA_ROOT_PREFIX}/envs/gslivm/lib/python3.9/site-packages/torch
COPY --from=torchbuild /opt/venv/lib/python3.9/site-packages/torch-*.dist-info ${MAMBA_ROOT_PREFIX}/envs/gslivm/lib/python3.9/site-packages/
ENV LD_LIBRARY_PATH=${MAMBA_ROOT_PREFIX}/envs/gslivm/lib/python3.9/site-packages/torch/lib:$LD_LIBRARY_PATH

COPY --from=torchbuild /opt/venv/lib/python3.9/site-packages/mpmath ${MAMBA_ROOT_PREFIX}/envs/gslivm/lib/python3.9/site-packages/mpmath
COPY --from=torchbuild /opt/venv/lib/python3.9/site-packages/sympy ${MAMBA_ROOT_PREFIX}/envs/gslivm/lib/python3.9/site-packages/sympy
COPY --from=torchbuild /opt/venv/lib/python3.9/site-packages/torchgen ${MAMBA_ROOT_PREFIX}/envs/gslivm/lib/python3.9/site-packages/torchgen

RUN git clone https://github.com/xieyuser/GS-LIVM.git && cd GS-LIVM \
    && micromamba install -y -n gslivm typing_extensions -c conda-forge \
    && micromamba install -y -n gslivm cuda-version=12.1 cuda-toolkit=12.1 cuda-nvtx=12.1.105 --file conda_pkgs.txt -c nvidia -c pytorch -c conda-forge \
    && micromamba clean -a -y

RUN sed -i 's|std::filesystem::path output_path = ".*";|std::filesystem::path output_path = "/workspace/catkin_ws/output";|' \
    /workspace/catkin_ws/src/GS-LIVM/include/gs/gs/parameters.cuh \
    && sed -i 's/message(FATAL_ERROR "Found two conflicting CUDA installs/message(WARNING "Found two conflicting CUDA installs/g' \
    ${MAMBA_ROOT_PREFIX}/envs/gslivm/lib/python3.9/site-packages/torch/share/cmake/Caffe2/public/cuda.cmake \
    && mkdir -p /workspace/catkin_ws/output/training

WORKDIR /workspace/catkin_ws

# Build arguments
ARG BUILD_GS=ON
ARG USE_LIVOX=OFF

# Build GS-LIVM inside the conda/ROS environment
COPY gpprocess.cu /workspace/catkin_ws/src/GS-LIVM/src/gp3d/gpprocess.cu
RUN micromamba run -n gslivm bash -lc '\
    catkin config --merge-devel --cmake-args \
        -DROS_EDITION=ROS1 \
        -DCMAKE_POSITION_INDEPENDENT_CODE=ON \
        -DCUDA_TOOLKIT_ROOT_DIR=/opt/conda/envs/gslivm/targets/x86_64-linux \
        -DCUDAToolkit_ROOT=/opt/conda/envs/gslivm/targets/x86_64-linux \
        -DBUILD_GS=${BUILD_GS} -DUSE_LIVOX=${USE_LIVOX} && \
    catkin clean -y && \
    catkin build gslivm'

########################
# Stage 3: runtime
########################
FROM ubuntu:20.04 AS runtime
SHELL ["/bin/bash", "-lc"]

ENV DEBIAN_FRONTEND=noninteractive \
    TZ=Etc/UTC

# System ROS + RViz (apt)
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates curl gnupg2 lsb-release \
    libglib2.0-0 libx11-6 libxext6 libxrender1 \
    libxrandr2 libxcursor1 libxi6 libgl1-mesa-glx \
    && echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" \
        > /etc/apt/sources.list.d/ros1-latest.list \
    && curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | apt-key add - \
    && apt-get update \
    && apt-get install -y --no-install-recommends ros-noetic-rviz \
    && rm -rf /var/lib/apt/lists/*

ARG MAMBA_ROOT_PREFIX=/opt/conda
ENV MAMBA_ROOT_PREFIX=${MAMBA_ROOT_PREFIX} \
    PATH=${MAMBA_ROOT_PREFIX}/bin:${PATH} \
    CONDA_DEFAULT_ENV=gslivm \
    LD_LIBRARY_PATH=${MAMBA_ROOT_PREFIX}/envs/gslivm/lib:${MAMBA_ROOT_PREFIX}/envs/gslivm/lib/python3.9/site-packages/torch/lib:${LD_LIBRARY_PATH}

COPY --from=build /usr/local/bin/micromamba /usr/local/bin/micromamba
COPY --from=build ${MAMBA_ROOT_PREFIX} ${MAMBA_ROOT_PREFIX}
COPY --from=build /workspace/catkin_ws /workspace/catkin_ws

ENV ROS_PACKAGE_PATH=/workspace/catkin_ws/src

CMD ["bash"]
