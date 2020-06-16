## Project 3D trajectory to 2D

Reference: [Mathematics of Computing the 2D Coordinates of a 3D Point](https://www.scratchapixel.com/lessons/3d-basic-rendering/computing-pixel-coordinates-of-3d-point/mathematics-computing-2d-coordinates-of-3d-points)

All coordinate systems:
- World coordinate system
- Local/Object coordinate system
- Camera coordinate system
- Screen/Image coordinate system
- NDC(Normalized Device Coordinate) coordinate system
- Raster coordinate system

### Object to World

The origin of Local coordinate system is in the center of bounding box of trajectory.
So the first step from Local to World is using translation matrix and rotation matrix to translate Local coordinate to World coordinate.
Since the way to rotate is by using mouse dragging, there are two directions to rotate by design: left-right = rotate around z axis; upper-down = rotate around x axis.
So there are two rotation matrices in the code: matrixRotationZ and matrixRotationX.

``` 
world_coordinates = (2I_4 - matrixTranslation) * matrixRotationZ * matrixRotationX * matrixTranslation * object_coordinates
```

### World to Camera

To avoid trajectory out of view, camera is set to be away from trajectory by distance of (2 * radius_of_trajectory).
(But in fact, notice that we are using orthogonal projection, the position of camera does not matter for the final coordinate result.)
And because the direction of axis of camera coordinates system is different from the direction of axis of world coordinates system, there is also one rotation matrix, so finally we have:

```
camera_coordinates = matrixRotation * matrixTranslation * world_coordinates
```

### Camera to Screen

Using orthogonal projection here, the result is simply the vector(3d_vector.X, 3d_vector.Y).

### Screen to NDC to Raster

Normalize screen coordinates to NDC first, and then change to raster coordinates.

```csharp
var normalizedX = (point.X + sizeOfScreen / 2) / sizeOfScreen;
var normalizedY = (point.Y + sizeOfScreen / 2) / sizeOfScreen;
var rasterX = Math.Floor(normalizedX * widthOfCanvas);
var rasterY = Math.Floor((1 - normalizedY) * heightOfCanvas);
```

![screen_to_ndc_to_raster](https://www.scratchapixel.com/images/upload/perspective-matrix/canvascoordsys.png?)