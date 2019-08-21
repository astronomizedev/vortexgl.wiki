### Creating A Vector2/Vector3/Vector4
First, require the Vortex Library.
```javascript
var vortex = require('vortexlib')
```
Now, you can create any of the three like so;
```javascript
var myVector2 = new vortex.Vector2(1, 2)
var myVector3 = new vortex.Vector3(1, 2, 3)
var myVector4 = new vortex.Vector4(1, 2, 3, 4)
```
And of course, once you made one, you can manipulate it.
```javascript
myVector2.x = 2
myVector3.x = 3
myVector4.x = 4
```
You can also add, subtract, multiply, and divide vectors.
```javascript
myVector2 = myVector2.add(myVector3) // adds the x and y values onto the Vector2
myVector3 = myVector3.add(myVector4) // adds the x, y, and z values onto the Vector3
```
