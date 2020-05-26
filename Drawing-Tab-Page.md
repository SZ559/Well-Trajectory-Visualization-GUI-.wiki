[Design details](https://github.com/SZ559/Well-Trajectory-Visualization-GUI-/blob/master/Documents/UI/drawing.png)

### Tab Header

`sizeOfCloseIcon = tab.Height - 2 * verticalPaddingForCloseIcon`

`tabHeaderName.Width = tab.Width - leftPadding - middleMargin - rightPadding - sizeOfCloseIcon`

`tabHeaderName.Height = tab.Height - 2 * verticalPaddingForHeaderName`

### View Panel

To calculate the scaling factor of trajectory, imagine using the smallest cuboid (`cubT`) to hold the trajectory in 3D space.
The three panels also form as a cuboid (`cubP`) with same length and width. 
And then calculate the scaling factor by shrinking or magnifying `cubT` as much as possible to be fitly holded up by `cubP`.

In our case, 

```csharp
        Single zoomInAxisParameter
        {
            get
            {
                float zoomInAxisParameter;
                if (zoomZ * (Width - leftPaddingX - rightPaddingX) > zoomXY * (Height - 2 * paddingY - spaceHeightForViewName))
                {
                    zoomInAxisParameter = (Height - 2 * paddingY - spaceHeightForViewName) / zoomZ;
                }
                else
                {
                    zoomInAxisParameter = (Width - leftPaddingX - rightPaddingX) / zoomXY;
                }
                return zoomInAxisParameter;
            }
        }
```