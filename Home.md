##Installation
You will need the following things in order to use RLG:

1. [A MuJoCo License](https://www.roboti.us/license.html) in order to activate the `mjpro131` folder
2. [OpenAI Gym](https://gym.openai.com/docs)
3. Gym's MuJoCo Interface which includes [mujoco-py](https://github.com/openai/mujoco-py)

##Usage

If all goes well, you should be able to run the `src/__main__.py` script of this package.
Either run `python src/. hand` or `python src/. door` from the root folder (where ever you cloned this repository). Running with `hand` displays a pick-n-place task while running with `door` displays a simple hinged door.

##Available tasks and robots
Tasks:

1. Opening a door (currently does not have a robot in the environment), which I developed
2. Lifting a can using a 7 degree-of-freedom robot arm, which is built using an example XML file on the MuJoCo website

Robots (downloaded using [MuJoCo Resources](http://www.mujoco.org/forum/index.php?resources/), some had errors and needed slight edits to work):

1. Baxter
2. Darwin
3. Hand/Claw
4. Barrett Hand
5. Atlas
6. PR2
7. Kinova arms
8. Snake swimmer
9. Beam balance

##Adding a Task or Robot
MuJoCo operates using XML files that describe 3D models. These XML files can be found under the `src/assets/` directory.
The task-related code is under `src/tasks` and the robot-related code is under `src/robots`.
The base classes respectively are `src/tasks/task.py` and `src/robots/robot.py`. Both extend a custom version of Gym's MuJoCo Env class.
