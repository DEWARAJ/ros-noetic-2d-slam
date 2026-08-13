# ROS Noetic 2D SLAM and Occupancy Mapping

A mobile-robotics workflow using ROS Noetic and Rawseeds datasets to generate occupancy maps, tune scan matching and loop closure, and compare estimated trajectories with ground truth.

## Workflow

- Ingested Rawseeds mobile-robot datasets into a ROS Noetic mapping pipeline.
- Generated 2D occupancy-grid maps from range observations.
- Tuned scan-matching behavior to improve local alignment.
- Tuned loop-closure behavior to reduce accumulated drift and improve map consistency.
- Compared estimated trajectory behavior with available ground truth.

## Technology

- ROS Noetic
- Rawseeds datasets
- Occupancy-grid mapping
- Scan matching
- Loop closure
- Ground-truth trajectory comparison

## Publication status

This is a documentation-first project repository. The original ROS launch files, configuration, maps, and datasets were not present in the available archive, so this repository records the verified workflow without presenting invented code or results.

## Measurements to add

Future documentation should publish absolute and relative trajectory error, map resolution, sequence length, loop count, and before/after drift measurements.

## Links

- [Engineering portfolio](https://dewarajraparthi.info)
- [LinkedIn](https://www.linkedin.com/in/dewaraj-raparthi-163b38421)

