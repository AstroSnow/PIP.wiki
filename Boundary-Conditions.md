There are several inbuilt boundary conditions that can be called. To describe this, we consider a test domain consisting of 5 cells, with 2 ghost cells either side, as shown in the Figure below:

![boundary_conditions](https://user-images.githubusercontent.com/29142729/47777583-f5db9080-dcec-11e8-82ce-e337cf8501f1.png)

Inbuild boundary conditions are described below

### Periodic (flag_bnd(i) = 1)

For all variables, the ghost cells are mapped as follows:

L1=4,
L2=5,
R1=1,
R2=2.
