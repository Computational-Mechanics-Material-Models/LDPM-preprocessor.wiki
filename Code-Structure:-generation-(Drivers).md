## Overview

These files are the main scripts used for driving all of the generation calculations and putting the functions in order.

## `driver_LDPMCSL.py`

This module contains the driver function for generating LDPM/CSL models. It includes methods for setting up the geometry, generating analysis objects, creating surface meshes, and placing particles. The script also handles visualization properties and writes output files for nodes, surface meshes, and particles.

### Key Functions and Features:

- **Input Reading**: Reads inputs from the GUI and returns them to the main script.
- **Output Directory**: Creates the output directory if it does not exist.
- **Geometry Generation**: Generates geometry and analysis objects.
- **Surface Mesh Generation**: Generates surface meshes and calculates extents.
- **Particle Placement**: Places particles into the geometry optionally using multiprocessing for efficiency.
- **Output Files**: Writes node data files, surface mesh files, and particle data files.
- **Visualization Files**: Generates VTK files for visualization in Paraview.
- **Material Properties**: Sets material properties, descriptions, and values based on selected constitutive equations and material parameter sets.

## `driver_SPHDEM.py`

This module contains the driver function for generating SPHDEM models. It includes methods for reading inputs, setting up the geometry, generating analysis objects, creating surface meshes, and placing particles. The script also handles visualization properties and writes output files for nodes, surface meshes, and particles.

### Key Functions and Features:

- **Input Reading**: Reads inputs from the GUI and returns them to the main script.
- **Output Directory**: Creates the output directory if it does not exist.
- **Geometry Generation**: Generates geometry and analysis objects.
- **Surface Mesh Generation**: Generates surface meshes and calculates extents.
- **Particle Placement**: Places particles into the geometry using multiprocessing for efficiency.
- **Output Files**: Writes node data files, surface mesh files, and particle data files.
- **Visualization Files**: Generates VTK files for visualization in Paraview.
- **Simulation Properties**: Adds appropriate simulation properties and descriptions.