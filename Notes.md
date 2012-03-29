# Notes

- Add boolean operation module based on network editor. It's also good for clipping side-branches and capping. 
- Add script for editing label maps

- Similarly to the BROWSER option, insert the QUERY option (could be useful in cases like vmtkimageviewer -ifile foo.vti - -pipe vmtkmarchingcubes -l QUERY - -pipe vmtksurfaceviewer)
- Level set initialization: limit to interactive box (either just for isosurface or for all)
- Level set segmentation: intermediate save option
- Fix quadratic projection for meshes with boundary layers (for every wedge in the boundary layer, apply same (or reduced) shift of mid-side nodes))
- Write triangle reorientation class based on consistently oriented normals
- Surface remeshing: avoid skrewy collapse for coarse meshes on small tubes
- Write vmtk-cfd input file generator
- Adapt flow extensions to flipped normals
- Add capping based on vtkWeightedTransformFilter?
- Add script based on vtkImplicitModeller
- Manual segmentation using: seeds -> RBF -> level set seeking minima of RBF.
- Level sets: undo chance after merging (in general: undo should be added to level sets, clipping, ...)
- Implement vmtkcenterlineselector

# Structural improvements

## vtkvmtkCenterlines

Create a new data type, vtkvmtkCenterlines derived from vtkPolyData (and that uses the vtp file format).
This will greatly simplify vmtk code and potentially incorporate functionality now in vtkCenterlineUtilities etc.
Right now the code is almost procedural, just to preserve vtkPolyData unmodified. It would instead be way better, from a design point of view, to have new data types (that could use the same file formats as their ancestors storing additional information in arrays) and simpler filters and operations.
This would also simplify managing trees or networks of centerlines.
Also, vtkvmtkCenterlines could be a base class that could have several specializations (e.g. centerlines meeting at a bifurcation center or not).

