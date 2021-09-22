# D2Q9 High Performance Lattice Boltzmann Simulator
A D2Q9 high performance lattice Boltzmann simulator, optimised for shared/distributed memory and homogeneous/heterogeneous compute systems via three implementations in OpenMP, OpenCL & MPI.

<table>
  <tr align="center">
    <th width="100%">Simulation</th>
  </tr>
  <tr align="center">
    <td><img src="outputs/simulation.gif" alt="Lattice Boltzmann simulation" width="100%"></td>
  </tr>
</table>

<table>
  <tr align="center">
    <th width="50%">OpenMP Scaling</th>
    <th width="50%">MPI Scaling</th>
  </tr>
  <tr align="center">
    <td><img src="outputs/omp_scaling.png" alt="OpenMP scaling graph" width="100%"></td>
    <td><img src="outputs/mpi_scaling.png" alt="MPI scaling graph" width="100%"></td>
  </tr>
</table>

<table>
  <tr align="center">
    <th width="33%">OpenMP Roofline</th>
    <th width="33%">OpenCL Roofline</th>
    <th width="33%">MPI Roofline</th>
  </tr>
  <tr align="center">
    <td><img src="outputs/omp_roofline.png" alt="OpenMP roofline graph" width="100%"></td>
    <td><img src="outputs/ocl_roofline.png" alt="OpenCL roofline graph" width="100%"></td>
    <td><img src="outputs/mpi_roofline.png" alt="MPI roofline graph" width="100%"></td>
  </tr>
</table>
