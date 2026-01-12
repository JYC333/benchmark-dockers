# GS-LIVM

## Setup Instructions
1. **Build the Docker Image**  
   ```bash
   docker compose build
   ```

2. **Run the Docker Container**  
   ```bash
   docker compose run --rm gs-livm bash
   ```

3. **Activate the Conda Environment and ROS Setup**  
   ```bash
   source /opt/conda/etc/profile.d/conda.sh
   micromamba activate gslivm
   source devel/setup.bash
   ```

4. **Launch the ROS Node**  
   ```bash
   roslaunch gslivm livo_botanic_garden.launch
   ```

## Directory Structure
- **data/**: Contains data files used in the project.
- **launch/**: Contains various ROS launch files for different configurations.
- **output/**: Directory for output files generated during execution.
