This section describes how to interface with the legacy VTK file format.  In general, there are three steps:

1. Convert the existing grid structure into one that vtkmofo recognizes
2. Convert any data from the grid structure (e.g., Temperature) into values vtkmofo recognizes
3. Call the write statement for vtkmofo

# Grid Structure
In principle, there are two main options:
* Structured grids
* Unstructured grids

# Data (Cells / Points)

# Call write statement