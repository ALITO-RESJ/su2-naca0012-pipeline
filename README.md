# su2-naca0012-pipeline

Automated 2D CFD validation pipeline for the NACA 0012 airfoil using Gmsh (Python API), SU2 v8.6.0 (Harrier), and ParaView 6.2.1.

## Status
- [x] Local environment setup (Python 3.14, Gmsh, SU2, ParaView)
- [ ] Gmsh parametric mesh generation (`coarse`, `medium`, `fine`)
- [ ] SU2 baseline & AoA sweep (`Inc_Turbulent_NACA0012` / NASA TMR validation)
- [ ] Convergence plots, grid independence table, and ParaView visuals
