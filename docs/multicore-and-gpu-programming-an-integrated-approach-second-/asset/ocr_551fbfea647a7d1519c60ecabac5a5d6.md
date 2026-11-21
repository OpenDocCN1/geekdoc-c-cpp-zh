```
out << obj.mass << " at (" << obj.x << ", " << obj.y << ") << obj.z << ") << endl;;
}
//
///////////////////////////////////////////////////////////////
int main (int argc, char **argv)
{
    mpi::environment env (argc, argv);
    mpi::communicator world;

    int rank = world.rank ();
    CenterOfMass m1(1.0 * rank, 1.0 * rank, 1.0 * rank, 1.0 * rank + 1);
    CenterOfMass m2;
    reduce (world, m1, m2, CenterOfMass (), 0);
    if (world.rank () == 0)
        cout << m2 << endl;
    return 0;
}
```

# 5.23 A case study: diffusion-limited aggregation

Diffusion-limited aggregation (DLA) is a crystal formation process, whereby particles performing Brownian motion (i.e., random motion in all directions) are “glued” together to form aggregates. The formations that result from this process are also known as Brownian trees.

DLA can be simulated in two dimensions by having a 2D grid of cells populated by moving particles and crystal parts. In the simulation code described below, we assume that each cell can be occupied by one or more free moving particles for simplicity. A particle becomes part of the crystal (and stops moving) when it moves into a cell that is in proximity of the already formed crystal. A visualization of the formed crystal over multiple iterations is shown in Fig. 5.26.

| 1000 Iter. | 2000 Iter. | 5000 Iter. | 10000 Iter. | 20000 Iter. |
| :---: | :---: | :---: | :---: | :---: |
| ![](image) | ![](image) | ![](image) | ![](image) | ![](image) |

FIGURE 5.26
The output of a DLA simulation for a grid of 200 x 200 cells with an initial population of 1000 particles, for different numbers of iterations.