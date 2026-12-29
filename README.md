# Vision-guided surface treatment simulation

How can a robot plan a coating pass when a measured surface differs from its drawing? This early Python robotics project combines simulated camera data with a drawing, estimates surface deviations and generates a sequence of tool positions.

[**Download the Python project**](https://github.com/DhanishRam/Automated-Blasting-Robot-Simulation/raw/refs/heads/main/files%20%281%29%20%283%29.zip) · [Run the demo](#run-the-demo) · [Read the example](#read-the-example)

## Read the example

Open `simulation_overview.png` and `metrics.png` in the extracted archive to inspect the surface, path and summary plots. The included `blast_waypoints.csv` has **2,012 waypoints**. These are the recorded ranges in that sample.

| Quantity | Minimum | Maximum |
| --- | ---: | ---: |
| X position | −130.5 mm | 116.5 mm |
| Y position | −89.5 mm | 96.5 mm |
| Z position | 683.93 mm | 723.76 mm |

The sample holds speed at 80 mm/s and standoff at approximately 203.85 mm while the surface height varies. Compare consecutive rows to follow a pass. These are simulated tool positions.

## How it works

| File in the archive | Role |
| --- | --- |
| `vision_engine.py` | Generate a synthetic surface, find edges and construct a point cloud. |
| `drawing_parser.py` | Load the drawing or generate the example geometry. |
| `fusion_engine.py` | Align the two inputs and assign treatment zones. |
| `path_planner.py` | Turn the fused map into waypoints and export CSV and JSON. |
| `simulator.py` | Draw the surface, planned path and summary metrics. |

## Run the demo

Extract the project ZIP. The original archive puts all Python files together, while `main.py` imports five files from a `modules` package. From the extracted folder containing `main.py`, prepare that layout once on macOS or Linux.

```sh
mkdir -p modules
cp vision_engine.py drawing_parser.py fusion_engine.py path_planner.py simulator.py modules/
touch modules/__init__.py
python3 -m venv .venv
source .venv/bin/activate
python -m pip install numpy opencv-python matplotlib scipy
python main.py --output output
```

On Windows, create the same folder structure and activate the environment with `.venv\Scripts\Activate.ps1`. The archive includes a broader `requirements.txt` for optional dependencies. Install `ezdxf` for DXF parsing.

Inspect the new images and exported waypoints in `output/`. The default pipeline uses a synthetic frame and a demo drawing. Although the CLI accepts `--image`, the current pipeline still calls the simulated frame generator.

**Scope.** This project explores geometric planning. It has no validated robot kinematics, collision clearance or physical process calibration. Keep the waypoints in simulation.
