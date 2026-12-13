# Post-Processing

This directory contains post-processing scripts and utilities for analyzing and visualizing fluid mechanics solutions in ParaView.

## Directory Structure

- [`1d/couette_flow/`](1d/couette_flow/): Post-processing scripts for 1D Couette flow.
  - [`source_analytical_solution_table.py`](1d/couette_flow/source_analytical_solution_table.py): ParaView Programmable Source script to generate analytical velocity profile tables.

## 1D Couette Flow

### Problem Description

Couette flow describes the laminar flow of a viscous, incompressible fluid between two parallel plates separated by a distance $H$. The bottom plate ($y = 0$) is stationary, while the top plate ($y = H$) moves in its own plane with a constant velocity $U$.

For a fluid initially at rest, the transient analytical solution for velocity $u(y, t)$ as a function of vertical coordinate $y$ and time $t$ is expressed by the Fourier series:

$$u(y, t) = U \frac{y}{H} + \sum_{n=1}^{\infty} \frac{2U}{\pi n} \exp\left(-\frac{n^2 \pi^2 \nu t}{H^2}\right) \cos(n\pi) \sin\left(\frac{n\pi y}{H}\right)$$

where:
- $H$: Distance between plates (channel height)
- $U$: Velocity of the moving plate
- $\nu$: Kinematic viscosity of the fluid
- $t$: Simulation time
- $y$: Spatial coordinate ($0 \le y \le H$)
- $n$: Series summation index

The script calculates solutions truncated at varying numbers of terms ($m \in \{1, 3, 5, 10, 100\}$) to demonstrate Fourier series convergence towards the exact profile.

### Visualization in ParaView

To visualize the analytical solution in ParaView using a **Programmable Source**:

1. **Create the Source**:
   - In the top menu, navigate to **Sources** &rarr; **Alphabetical** (or **Recent**) &rarr; **Programmable Source**.
2. **Configure Properties**:
   - Under the **Properties** tab, set **Output Data Set Type** to `vtkTable`.
   - Copy the entire code from [`source_analytical_solution_table.py`](1d/couette_flow/source_analytical_solution_table.py) and paste it into the **Script** text area.
3. **Execute**:
   - Click the **Apply** button.
4. **Inspect & Plot Data**:
   - **Field Data**: Contains scalar parameters `t`, `H`, `U`, and `nu`.
   - **Row Data**: Contains vertical positions `y` and truncated series velocity profiles (`u001`, `u003`, `u005`, `u010`, `u100`).
   - Use a **Line Chart View** or the **Plot Data** filter to plot velocity profiles $u$ across channel height $y$.
