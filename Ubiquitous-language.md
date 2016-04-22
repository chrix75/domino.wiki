# Definitions

Term | Definition
-----|------------
Processing | A processing is a group of tasks.
Task | An action to do. An action has a name, parameters and the work todo is divide into steps. Those parameters are used to initialize the steps. Each step inside a task should have an unique name. The same rule is applied for task parameters.
Step | The work unit for tasks. A Step can have sub steps and have parameters. The parameters are initialized either by the task parameters or computed while running.
Parameter | A parameter gives data for task completion. 
Running State | Describes the state for a step or a task. The task's state is computed from its steps' state.

## Running states

State | Note
------|-----
TO_CONFIGURE | The initial state of a task or a step.
READY | The task or the step are ready to go.
STARTING |
RUNNING | 
STOPPING |
STOPPED |
ERROR |
SUCCESS |




