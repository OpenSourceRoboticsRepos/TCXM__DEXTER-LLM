# CLAUDE.md

## What this is

DEXTER-LLM (Zhu, Chen, Zhang, Guo, Li, "DEXTER-LLM: Dynamic and Explainable Coordination of Multi-Robot Systems in
Unknown Environments via Large Language Models", IROS 2025, arXiv 2508.14387): a ROS 1 Noetic simulation in which
an LLM decomposes tasks (fires, injured persons, ...) into subtasks, a MILP assigns the subtasks to 8 robots
(UAVs and UGVs), and ego_planner moves the robots. New tasks and resources arrive during the mission.

## Layout (catkin workspace, packages in `src/`)

- `test/` - the experiment: `launch/map*.launch`, `sim*.launch`, `test*.launch`, `rviz.launch` (`_ice` = arctic
  scenario), `files/*_script.txt` (timed events), `files/*_llm.json` (prompt), `files/*_llm_preset.json` (recorded
  answers), `scripts/task_manager.py` (main node), `task_database.py`, `scripts_player.py`.
- `task_gen_llm/` - service `/gen_tasks`; `mode` = `preset` (default, recorded answers), `auto` (OpenAI-style API), `manual`.
- `task_alloc_milp/` (submodule) - service for the assignment MILP: cvxpy model, `solver=cp.GUROBI`.
- `simple_world_sim/` - robots as state machines (idle, moving, waiting, performing 10 s).
- `ego_planner/` (submodule, ego_planner_swarm fork) - trajectory planning and a simple quadrotor simulator.
- `gantt_ros/` - draws the predicted schedule.

## Build / run (upstream)

```bash
git submodule update --init
catkin_make
roslaunch test map.launch     # then sim.launch, then test.launch, in separate terminals (map_ice, sim_ice, test_ice)
```

The two `.pcd` maps come from Google Drive (`docker/fetch_maps.sh <folder>`); `src/test/logs/` must exist.

## Docker (replication)

- `Dockerfile` (`ros:noetic-perception-focal`, CPU only): builds all packages; runs `docker/run_demo.sh` as a normal user.
- `docker/run_demo.sh` - solver test, then the arctic mission (`FULL=1`: also the chemical plant) with the unmodified launch files, without rviz; prints
  each criterion and `[demo] RESULT: PASS|FAIL` for the working parts (`STRICT=1`: all criteria). Variables: `FULL`, `STRICT`, `REMARKS`, `SCENARIOS`, `MAPS`, `DEMO_OUT`, `SOLVER_CASES`, `MISSION_TIMEOUT`.
- `docker/gurobi_highs/gurobipy.py` - stand-in (HiGHS) for the gurobipy names that cvxpy uses. Not Gurobi.
- `docker/test_solver.py`, `docker/schedule_model.py` - compare it with GLPK and with a brute force.
- `docker/mission_recorder.py`, `docker/check_mission.py` - record a mission and check it independently of the planner.
