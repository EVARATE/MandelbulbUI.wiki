## Interface

![User interface (Feb 20 2020)](https://i.imgur.com/k4u4Tmc.png)

1. **File:** Exporting and importing Objects
2. **Object:** Processing of objects (e.g. Filter hull, generate mesh)
3. **Help:** Information about the project and application
4. **Item list:** Here all loaded items are shown. They can be manipulated with the above buttons.
5. **Mandelbulb Generator:** Here one can enter the input variables for generating the mandelbulb set.
6. **Generate Button:** Generate the set with the input values
7. **Auto Hull:** Automatically generate the hull after the set has been generated
8. **Show viewport:** Whether or not to render the viewport
9. **Viewport:** This shows a 3d representation of the chosen object. (Only point clouds for now)

## Features

- **Filter Hull:** Removes all points of a cloud which are fully surrounded by other points. This preserves the shape of the cloud and essentially gets rid of the volume.
- **Generate Mesh:** Generates a triangle mesh from a point cloud via the marching cubes algorithm. It is recommended to not use a 'hull cloud' but the raw mandelbulb cloud as input to prevent the creation of unnecessary triangles. So far the mesh is very inefficient. Each triangle saves the coordinates of all of its three vertices even if the same vertex is part of multiple triangles. If you want to use the mesh I recommend importing it into e.g. blender and remove all overlapping vertices and calculate normals.

## Import/Export

- **Internal Pointcloud format:** So far the only format that can be loaded. This format contains all relevant data to fully reinitialize a point cloud. Each point can either exist (1) or not exist (0) at a certain position. It represents the entries of a 3d boolean matrix. The filename extension is `.bin`.

- **Coordinates:** A coordinate list of all existing points of a point cloud. Each line contains one  `x y z` coordinate. The filename extension is `.txt`.

- **Mesh:** Exports a mesh in the `.obj` format. At the time of writing this each triangle has its 3 vertex coordinates saved individually even if the same vertices are also part of another triangle. This is easy to code but very inefficient and will be fixed in upcoming releases.