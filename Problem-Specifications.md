## Objective
- **Primary**: The agent is given a high-level objective, such as finding or navigating to a target. The agent must be able to navigate to the objective with limited information.
- **Secondary**: Minimize the total time spent reaching the target. Note that the shortest-distance path may not necessarily be the path that takes the least time.

## Reward
- A fixed penalty should be given for hitting obstacles.
- A reward will be given for reaching the goal, and the reward will be multiplied by a "discount" value (between 0 and 1) at each timestep that the agent spends in the environment.

## Inputs
- Input will be in the form of an occupancy grid or an incomplete map (the map will be filled in by the system architecture, but the agent should be able to function despite an incomplete map).
- Additionally, the agent will know the size of the field and its x,y coordinates within that field.

## Outputs
- Output should be actions at each timestep that instruct the robot on which direction to move and with how much power.
- The agent should also be able to handle cases when the physical robot is not moving in the intended direction (e.g., due to slipping, hardware problems, etc.).
