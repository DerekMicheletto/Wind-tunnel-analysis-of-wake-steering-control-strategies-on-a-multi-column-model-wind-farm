# Wind-tunnel analysis of wake-steering control strategies on a multi-column model wind farm
This repository contains the data from the experimental campaign evaluating  wake-steering control on a 3X3 model wind farm.

The turbines used in this study have the following properties:

  - Diameter D=0.15 m
  - Hub height h=0.156 m

The turbines are numbered from 1 to 9 as follows:
- Turbines 1, 2, and 3 belong to the first row, perpendicular to the incoming-flow direction.
- Turbines 4, 5, and 6 belong to the second row.
- Turbines 7, 8, and 9 belong to the third row.

- Turbines 1, 4, and 7 belong to the left column, when the farm is observed from an upstream perspective.
- Turbines 2, 5, and 8 belong to the central column. 
- Turbines 3, 6, and 9 belong to the right column.

  ## Experimental data
The files [EXP1](./Data/EXP1.txt), [EXP2](./Data/EXP2.txt), [EXP3_U8](./Data/EXP3_IU8.txt) and [EXP3_U9](./Data/EXP3_IU9.txt) contain the farm data for all the tested configurations, i.e. combinations of yaw angles.
  
  Each row corresponds to a different configuration. The columns are arranged as follows:
  
  $\gamma_1,~~...,~\gamma_9, ~~ C_{P,\rm{farm}}, ~~ C_{P1}, ~~ ..., ~~ C_{P9}, ~~ C_{T2}, ~~ C_{T5}, ~~ C_{T8},  ~~ C_{T2,std}, ~~ C_{T5,std}, ~~ C_{T8,std}, ~~ U_{\rm{hub}}, ~~ \rho$  

  where:
  - $\gamma_i$ is the yaw angle of the i-th turbine.
  - $C_{P,\rm{farm}}$ is the farm power coefficient.
  - $C_{Pi}$ is the power coefficient of the i-th turbine.
  - $C_{Ti}$ is the thrust coefficient of the i-th turbine. Note that the thrust force was only measured for the turbines in the central column.
  - $C_{Ti,std}$ is the standard deviation of the thrust coefficient time series measured during the corresponding configuration.
  - $U_\rm{hub}$ (m/s) is the velocity at hub height, estimated from the velocity measured with a Prandtl tube install at the test-section ceiling using a constant transfer function.
  - $\rho$ (kh/m^3) is the fluid density.
  
  
  
