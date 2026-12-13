# Computational Fluid Dynamics in Python (cfd-python)

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE.txt)

**cfd-python** is a Python-based toolkit designed for numerical modeling, analytical solutions, and post-processing of fluid mechanics problems.

This project is part of a multi-language CFD initiative:

- **`cfd`**: Core suite implemented in C++.
- **`cfd-python`**: Python implementation for rapid prototyping, numerical methods, and visualization.
- **`cfd-rust`**: Rust implementation emphasizing performance, modern ergonomics, and memory safety.

## Project Structure

This repository is organized into modular components:

- [`post_processing`](post_processing/): Scripts and utilities for simulation visualization and data processing in ParaView, including programmable sources and filters for analytical solutions.

## Getting Started

### Prerequisites

- [Python](https://www.python.org/) (3.8 or later recommended)
- [NumPy](https://numpy.org/)
- [ParaView](https://www.paraview.org/) (tested with ParaView 5.13.3) for visualization

### Usage

Currently, the project provides ParaView Programmable Source scripts for generating analytical solutions (e.g., Couette flow).

1. Launch **ParaView**.
2. Go to **Sources** &rarr; **Alphabetical** (or **Recent**) &rarr; **Programmable Source**.
3. In the **Properties** panel:
   - Set **Output Data Set Type** to `vtkTable`.
   - Copy the code from the desired script (e.g., [`source_analytical_solution_table.py`](post_processing/1d/couette_flow/source_analytical_solution_table.py)) and paste it into the **Script** text box.
4. Click **Apply**.
5. Visualize the resulting dataset using ParaView views such as **SpreadSheet View** or **Line Chart View** / **Plot Data**.

For more details, see the [`post_processing` documentation](post_processing/README.md).

## Contributing

Contributions are welcome! Planned additions include 1D, 2D, and 3D numerical solvers, benchmarking cases, and cross-verification with C++ and Rust implementations.

## License

This project is licensed under the [MIT License](LICENSE.txt).
