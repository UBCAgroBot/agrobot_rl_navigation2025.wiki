### Problem specifications: 
**Goal**: Agent is given a high level objective (such as find/navigate to target)

**Reward**: Penalty is given for hitting obstacles, reward is given based on time taken to target

**Inputs**: 
- Input will be in the form of an occupancy grid / an incomplete map (map will be filled in by system architecture, but agent should be able to function DESPITE an incomplete map)
- Additionally, the agent will know the size of the field AND it’s x,y coordinates in that field

**Outputs**:
- Output should be actions each timestep which tell the robot which direction to go, with how much power 
- The agent should also be able to handle a case when the physical robot isn’t going in the direction it’s supposed to (i.e. slipping, hardware problems, etc.)
