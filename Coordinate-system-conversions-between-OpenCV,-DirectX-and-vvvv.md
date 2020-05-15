# Coordinate Systems
## OpenCV 
OpenCV is often dealing with two dimensional images which are represented by matrices of pixels, where the first pixel is the one located at the top left of the image and is referred to using the coordinate `(0, 0)` `(x=0, y=0)`. Every subsequent pixel has a coordinate `(x, y)` where the value of _x_ symbolizes the horizontal position of the pixel and _y_ symbolizes the vertical position of the pixel. For any image we can define a coordinate system which contains all of its pixels ranging from `(0, 0)` to `(imageWidth - 1, imageHeight - 1)`.

In this 2D coordinate system, the _x_ or horizontal dimension increases in value towards the right. In the case of the _y_ or vertical dimension the value increases towards the bottom.

In some scenarios it is also necessary to describe three-dimensional objects in OpenCV, such as when you are calibrating a camera or projector, or when you need to estimate the 3D position and orientation of an object within an image. For these cases a third dimension _z_ is introduced into the mix, allowing any point in a three-dimensional space to have a coordinate of `(x, y, z)`. 

In the case of OpenCV, the _z_ dimension increases away form the viewer’s eye.
The combination of these three dimensions and the direction in which they increase and decrease value makes OpenCV’s coordinate system a _right-handed coordinate system_ (_x_ grows towards the right, _y_ grows towards the bottom and _z_ grows away from the viewer’s eye).

It is also important to note that in OpenCV when dealing with 2D images, the units are almost always in pixels.

<p align="center">
<br/>
<img src="https://i.stack.imgur.com/4iFEV.png" width="40%" alt="Coordinate system used by OpenCV">
</p>
<p align="center">
Figure 1. Coordinate system used by OpenCV. (<a href="https://i.stack.imgur.com/4iFEV.png">source</a>)
</p>

## DirectX
In contrast to OpenCV’s coordinate system, DirectX changes one major component. The vertical or _y_ axis grows in value in the opposite direction of OpenCV’s coordinate system.

This means that for a given 3D point in space, the value of _x_ grows towards the right, the value of _y_ grows towards the top, and the value of _z_ grows away from the viewer’s eye. This is also known as a _left-handed coordinate system_. Note that only the direction in which _y_ grows has changed while _x_ and _z_ behave in the same way as OpenCV.

<p align="center">
<br/>
<img src="/vvvv/VL.OpenCV/wiki/images/Figure2.png" width="25%" alt="Coordinate system used by DirectX.">
</p>
<p align="center">
Figure 2. Coordinate system used by DirectX. (<a href="https://www.e-reading.club/chapter.php/143437/14/Pike_-_DirectX_8_Programming_Tutorial.html">source</a>)
</p>

# Point Conversions
## Converting 2D points from DirectX to OpenCV
When passing image coordinates from DirectX as arguments for OpenCV operations it is important to convert the values coming from DirectX’s projection space into a 2D pixel space. 

In order to do this it is necessary to map the coordinate values from their `(-1, 1)` (top-left corner in DirectX) to `(1, -1)` (bottom-right corner in DirectX) range into a `(0, 0)` to `(imageWidth, imageHeight)` range as shown below.

<p align="center">
<br/>
<img src="/vvvv/VL.OpenCV/wiki/images/Figure3.png" width="50%" alt="VL patch converting DirectX image points to OpenCV image points.">
</p>
<p align="center">
Figure 3. VL patch converting DirectX image points to OpenCV image points.
</p>

## Converting 3D points from DirectX to OpenCV
When passing object (3D) coordinates from DirectX as arguments for OpenCV operations it is important to convert them from DirectX’s left-handed coordinate space into a right-handed space as expected by OpenCV. 

In order to do this it is necessary to negate or invert the direction of the value of _y_ for all 3D positions as shown below.

<p align="center">
<br/>
<img src="/vvvv/VL.OpenCV/wiki/images/Figure4.png" width="40%" alt="VL patch converting DirectX object points to OpenCV object points.">
</p>
<p align="center">
Figure 4. VL patch converting DirectX object points to OpenCV object points.
</p>

# Generating transformation matrices
## Generating a View transformation matrix using OpenCV’s extrinsics
Some OpenCV operations such as CalibrateCamera return _extrinsics information_, also referred to as the _rotation and translation vectors_. In order to construct a View transformation 4x4 matrix using this information, several steps are required.

### Using Rodrigues to convert the rotation vector into a rotation matrix
OpenCV’s Rodrigues function serves the purpose of converting a 1x3 rotation vector into a 3x3 rotation matrix and vice versa. Feeding this function the rotation vector obtained from OpenCV’s CalibrateCamera function will output a 3x3 rotation matrix which will be used later on to construct the desired 4x4 View Transformation matrix.

### Combining the rotation matrix with the translation vector
In this stage the 3x3 rotation matrix is combined with the 1x3 translation vector to create a 4x3 matrix. Assuming the translation vector has the following form:


<table>
  <tr>
    <td>t0</td><td>t1</td><td>t2</td>
  </tr>
</table>

And assuming the rotation matrix returned by Rodrigues has the following form:

<table>
  <tr>
    <td>r0</td><td>r1</td><td>r2</td>
  </tr>
  <tr>
    <td>r3</td><td>r4</td><td>r5</td>
  </tr>
  <tr>
    <td>r6</td><td>r7</td><td>r8</td>
  </tr>
</table>


Then the resulting 4x3 matrix will look like so:

<table>
  <tr>
    <td>r0</td><td>r1</td><td>r2</td>
  </tr>
  <tr>
    <td>r3</td><td>r4</td><td>r5</td>
  </tr>
  <tr>
    <td>r6</td><td>r7</td><td>r8</td>
  </tr>
    <td>t0</td><td>t1</td><td>t2</td>
  </tr>
</table>

### Inserting the fourth matrix column
At this stage the matrix is ready for its final modification, the introduction of the fourth column, which in the case of a View Transformation matrix is equal to the vector `(0, 0, 0, 1)`.

<table>
  <tr>
    <td>r0</td><td>r1</td><td>r2</td><td>0</td>
  </tr>
  <tr>
    <td>r3</td><td>r4</td><td>r5</td><td>0</td>
  </tr>
  <tr>
    <td>r6</td><td>r7</td><td>r8</td><td>0</td>
  </tr>
    <td>t0</td><td>t1</td><td>t2</td><td>1</td>
  </tr>
</table>

Note that it is important to keep in mind the matrix notation used by your target environment. For example the matrix notation used in DirectX is different from that used in OpenCV and thus requires the 3x3 rotation matrix to be transposed before it is inserted in the final 4x4 matrix. The result of such a process is shown below.

<table>
  <tr>
    <td>r0</td><td>r3</td><td>r6</td><td>0</td>
  </tr>
  <tr>
    <td>r1</td><td>r4</td><td>r7</td><td>0</td>
  </tr>
  <tr>
    <td>r2</td><td>r5</td><td>r8</td><td>0</td>
  </tr>
    <td>t0</td><td>t1</td><td>t2</td><td>1</td>
  </tr>
</table>

## Generating a Projection transformation matrix using OpenCV’s intrinsics
Some OpenCV operations such as CalibrateCamera return _intrinsics information_, also referred to as the _camera matrix and distortion coefficients_. In order to construct a Projection transformation 4x4 matrix using this information several steps are required.

### Combining the camera matrix with an empty translation vector
In this step the 3x3 camera matrix is combined with a 1x3 empty translation vector with the values `(0, 0, 0)` to create a 4x3 matrix. 

Assuming the translation vector has the following form:

<table>
  </tr>
    <td>t0</td><td>t1</td><td>t2</td>
  </tr>
</table>

And assuming the camera matrix returned by CalibrateCamera has the following form:

<table>
  <tr>
    <td>cm0</td><td>cm1</td><td>cm2</td>
  </tr>
  <tr>
    <td>cm3</td><td>cm4</td><td>cm5</td>
  </tr>
  <tr>
    <td>cm6</td><td>cm7</td><td>cm8</td>
  </tr>
</table>

Then the resulting 4x3 matrix will look like so:
 
<table>
  <tr>
    <td>cm0</td><td>cm1</td><td>cm2</td>
  </tr>
  <tr>
    <td>cm3</td><td>cm4</td><td>cm5</td>
  </tr>
  <tr>
    <td>cm6</td><td>cm7</td><td>cm8</td>
  </tr>
  </tr>
    <td>t0</td><td>t1</td><td>t2</td>
  </tr>
</table>

### Inserting the fourth matrix column
At this stage the matrix is ready for its final modification, the introduction of the fourth column which in the case of a Projection Transformation matrix is equal to the vector `(0, 0, 1, 0)`.

<table>
  <tr>
    <td>cm0</td><td>cm1</td><td>cm2</td><td>0</td>
  </tr>
  <tr>
    <td>cm3</td><td>cm4</td><td>cm5</td><td>0</td>
  </tr>
  <tr>
    <td>cm6</td><td>cm7</td><td>cm8</td><td>1</td>
  </tr>
  </tr>
    <td>t0</td><td>t1</td><td>t2</td><td>0</td>
  </tr>
</table>

Note that it is important to keep in mind the matrix notation used by your target environment. For example the matrix notation used in DirectX is different from that used in OpenCV and thus requires the 3x3 camera matrix to be transposed before it is inserted in the final 4x4 matrix. The result of such a process is shown below.

<table>
  <tr>
    <td>cm0</td><td>cm3</td><td>cm6</td><td>0</td>
  </tr>
  <tr>
    <td>cm1</td><td>cm4</td><td>cm7</td><td>0</td>
  </tr>
  <tr>
    <td>cm2</td><td>cm5</td><td>cm8</td><td>1</td>
  </tr>
  </tr>
    <td>t0</td><td>t1</td><td>t2</td><td>0</td>
  </tr>
</table>

# Transformation matrix conversions
## Converting a View transformation matrix from OpenCV space to DirectX space
In order to prepare an OpenCV space View transformation matrix to be used in DirectX space it must be scaled against a vector of `(1, -1, 1)`, this inverts the direction of the _y_ dimension inside the matrix.

<p align="center">
<br/>
<img src="/vvvv/VL.OpenCV/wiki/images/Figure13.png" width="30%" alt="VL patch converting an OpenCV space View matrix to a DirectX space View matrix.">
</p>
<p align="center">
Figure 5. VL patch converting an OpenCV space View matrix to a DirectX space View matrix.
</p>

## Converting a Projection transformation matrix from OpenCV space to DirectX Space
In order to prepare an OpenCV space Projection transformation matrix to be used in DirectX a few steps are needed:

### Transforming the matrix from pixel space to DirectX projection space
In this step the OpenCV space Projection matrix contains information laid out in pixel space (see Converting 2D points from DirectX to OpenCV) where the coordinates range from `(0, 0)` to `(imageWidth, imageHeight)`. The resulting matrix must contain equivalent information but the range must be mapped to a normalized space of `(-1, 1)` to `(1, -1)`. This step can be achieved in a number of ways, the following is one particular implementation:

<p align="center">
<br/>
<img src="/vvvv/VL.OpenCV/wiki/images/Figure14.png" width="65%" alt="VL patch converting values from pixel space to normalized space.">
</p>
<p align="center">
Figure 6. VL patch converting values from pixel space to normalized space.
</p>

The matrix resulting from the process in Figure 6 can now be multiplied against our original Projection matrix to map the values to our desired normalized space like so:

<p align="center">
<br/>
<img src="/vvvv/VL.OpenCV/wiki/images/Figure15.png" width="40%" alt="VL patch converting values within the Projection matrix into normalized values.">
</p>
<p align="center">
Figure 7. VL patch converting values within the Projection matrix into normalized values.
</p>

### Applying Near and Far Perspective
The resulting matrix is already in normalized space, it is now necessary to apply the desired perspective based on Near and Far values of our virtual camera as specified by DirectX [here](https://docs.microsoft.com/en-us/windows/desktop/direct3d9/d3dxmatrixperspectivefovlh). 

<p align="center">
<br/>
<img src="/vvvv/VL.OpenCV/wiki/images/Figure16.png" width="50%" alt="DirectX Near and Far transformation matrix specification. zf = far, zn = near.">
</p>
<p align="center">
Figure 8. DirectX Near and Far transformation matrix specification. _zf_ = far, _zn_ = near.
</p>

This is one way of achieving this effect in VL:

<p align="center">
<br/>
<img src="/vvvv/VL.OpenCV/wiki/images/Figure17.png" width="50%" alt="Applying DirectX Near and Far to the Projection transformation matrix.">
</p>
<p align="center">
Figure 9. Applying DirectX Near and Far to the Projection transformation matrix.
</p>

## Converting a Projection transformation matrix from DirectX space to vvvv Projection Space
Although vvvv relies on DirectX and its left-handed coordinate system to do its 2D and 3D rendering, there is one special aspect about the projection space in vvvv:


### Definition of projection space
DirectX projection space has the following ranges:

x: -1 to 1<br/>
y: -1 to 1<br/>
z: 0 to 1<br/>

In vvvv however projection space has the following ranges:

x: -1 to 1<br/>
y: -1 to 1<br/>
z: -1 to 1<br/>

This one unit difference in the negative direction of the _z_ axis is what needs to be compensated for.

### Correcting Projection space for vvvv
Some special steps are needed in order to convert the DirectX space Projection transformation matrix to be compliant with vvvv’s Projection space. First a scale on the _z_ dimension needs to happen, the current _z_ values need to scale to cover twice their original range, this can be achieved by scaling the matrix using the vector `(1, 1, 2)`. 

At this point the resulting range is:

x: -1 to 1<br/>
y: -1 to 1<br/>
z: 0 to 2<br/>

This is already correct in scale, but the _z_ range needs one final adjustment, its values need to range from -1 to 1, not from 0 to 2, thus a translation of `(0, 0, -1)` is necessary to achieve the final result.
These last few steps can be seen in this VL implementation:


<p align="center">
<br/>
<img src="/vvvv/VL.OpenCV/wiki/images/Figure18.png" width="50%" alt="Converting a DirectX Projection Transformation matrix to vvvv’s Projection space.">
</p>
<p align="center">
Figure 10. Converting a DirectX Projection Transformation matrix to vvvv’s Projection space.
</p>

This is what the complete process looks like using the operations described above in VL:

<p align="center">
<br/>
<img src="/vvvv/VL.OpenCV/wiki/images/Figure19.png" width="50%" alt="VL patch converting an OpenCV space Projection matrix to a vvvv Projection matrix.">
</p>
<p align="center">
Figure 11. VL patch converting an OpenCV space Projection matrix to a vvvv Projection matrix.
</p>