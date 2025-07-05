# ASG3: 3D Camera Systems and Texture Mapping

## Overview

This assignment introduces advanced 3D graphics concepts including camera systems, texture mapping, and interactive 3D environments. Students implement a 3D world with a flying bee character, featuring first-person camera controls, texture mapping, and a complex 3D scene with skybox and terrain.

## Problem Statement

Create an interactive 3D environment with a camera system that allows first-person navigation. The scene should include textured objects, a skybox, terrain, and an animated character. Implement mouse and keyboard controls for camera movement and scene interaction.

## Key Concepts

### Camera Systems
- **View Matrix**: Camera positioning and orientation
- **Projection Matrix**: Perspective projection for 3D to 2D conversion
- **First-Person Controls**: Mouse look and keyboard movement
- **Camera Constraints**: Limiting movement within scene boundaries

### Texture Mapping
- **UV Coordinates**: Texture coordinate mapping to geometry
- **Multiple Textures**: Managing multiple texture units
- **Texture Loading**: Asynchronous texture loading and binding
- **Texture Filtering**: Minification and magnification filters

### 3D Scene Management
- **Scene Graph**: Hierarchical organization of 3D objects
- **Skybox**: Infinite background environment
- **Terrain**: Ground plane with texture mapping
- **Character Animation**: Animated objects within the scene

## Architecture

### Core Components

#### Advanced Shader Programs
```glsl
// Vertex Shader with UV coordinates
attribute vec4 a_Position;
attribute vec2 a_UV;
varying vec2 v_UV;
uniform mat4 u_ModelMatrix;
uniform mat4 u_ViewMatrix;
uniform mat4 u_ProjectionMatrix;
void main() {
  gl_Position = u_ProjectionMatrix * u_ViewMatrix * u_ModelMatrix * a_Position;
  v_UV = a_UV;
}

// Fragment Shader with texture sampling
varying vec2 v_UV;
uniform sampler2D u_Sampler0;
uniform sampler2D u_Sampler1;
uniform int u_whichTexture;
void main() {
  if(u_whichTexture == 0) {
    gl_FragColor = texture2D(u_Sampler0, v_UV);
  } else if(u_whichTexture == 1) {
    gl_FragColor = texture2D(u_Sampler1, v_UV);
  }
}
```

#### Camera System
```javascript
class Camera {
  constructor() {
    this.eye = new Vector3([0, 0, 3]);
    this.at = new Vector3([0, 0, -100]);
    this.up = new Vector3([0, 1, 0]);
    this.speed = 0.5;
  }
  
  moveForward() {
    let f = this.at.sub(this.eye);
    f = f.normalize();
    f = f.mul(this.speed);
    this.eye = this.eye.add(f);
    this.at = this.at.add(f);
  }
  
  moveBackwards() {
    let f = this.eye.sub(this.at);
    f = f.normalize();
    f = f.mul(this.speed);
    this.eye = this.eye.add(f);
    this.at = this.at.add(f);
  }
  
  moveLeft() {
    let f = this.at.sub(this.eye);
    let s = Vector3.cross(this.up, f);
    s = s.normalize();
    s = s.mul(this.speed);
    this.eye = this.eye.add(s);
    this.at = this.at.add(s);
  }
  
  moveRight() {
    let f = this.at.sub(this.eye);
    let s = Vector3.cross(f, this.up);
    s = s.normalize();
    s = s.mul(this.speed);
    this.eye = this.eye.add(s);
    this.at = this.at.add(s);
  }
}
```

#### Texture Management
```javascript
function initTextures() {
  // Initialize texture objects
  for (let i = 0; i < 8; i++) {
    g_textures[i] = gl.createTexture();
    gl.bindTexture(gl.TEXTURE_2D, g_textures[i]);
    gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, 1, 1, 0, gl.RGBA, gl.UNSIGNED_BYTE, new Uint8Array([255, 255, 255, 255]));
  }
  
  // Load texture images
  loadTexture(0, 'img/sky.jpg');
  loadTexture(1, 'img/ground.jpg');
  loadTexture(2, 'img/grass.jpg');
  loadTexture(3, 'img/wood.jpg');
}

function sendTextureToTEXTURE0(image) {
  gl.bindTexture(gl.TEXTURE_2D, g_textures[0]);
  gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, image);
  gl.generateMipmap(gl.TEXTURE_2D);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR_MIPMAP_LINEAR);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
}
```

#### Interactive Controls
```javascript
function keydown(ev) {
  if (ev.keyCode == 87) { // W key
    g_camera.moveForward();
  } else if (ev.keyCode == 83) { // S key
    g_camera.moveBackwards();
  } else if (ev.keyCode == 65) { // A key
    g_camera.moveLeft();
  } else if (ev.keyCode == 68) { // D key
    g_camera.moveRight();
  } else if (ev.keyCode == 81) { // Q key
    g_camera.panLeft();
  } else if (ev.keyCode == 69) { // E key
    g_camera.panRight();
  }
  renderAllShapes();
}

function mouseLook(ev) {
  let sensitivity = 0.5;
  let movementX = ev.movementX || ev.mozMovementX || ev.webkitMovementX || 0;
  let movementY = ev.movementY || ev.mozMovementY || ev.webkitMovementY || 0;
  
  g_camera.panLeft(movementX * sensitivity);
  g_camera.panUp(movementY * sensitivity);
  renderAllShapes();
}
```

### File Structure
```
asg3/
├── World.js             # Main 3D application
├── World.html           # HTML interface
├── Camera.js            # Camera system implementation
├── Triangle.js          # Triangle primitive with UV
├── Cube.js             # Cube primitive with UV
├── Circle.js           # Circle primitive
├── img/                # Texture images
│   ├── sky.jpg
│   ├── ground.jpg
│   ├── grass.jpg
│   └── wood.jpg
└── lib/                # WebGL utilities
    └── cuon-matrix-cse160.js
```

## Build and Run Instructions

### Prerequisites
- Modern web browser with WebGL support
- No additional dependencies required

### Running the Application
1. Open `World.html` in a web browser
2. Use WASD keys for camera movement
3. Use mouse for camera look controls
4. Use Q/E keys for camera panning
5. Explore the 3D environment with textured objects

### Controls
- **W/A/S/D**: Forward/Left/Backward/Right movement
- **Q/E**: Left/Right panning
- **Mouse**: Look around (first-person camera)
- **Shift+Click**: Toggle bee wing animation
- **Real-time Updates**: All camera movements update immediately

## File Guide

### `World.js`
- **`main()`**: WebGL initialization and camera setup
- **`setupWebGL()`**: 3D context setup with depth testing
- **`connectVariablesToGLSL()`**: Shader variable binding
- **`initTextures()`**: Texture loading and initialization
- **`keydown(ev)`**: Keyboard input handling
- **`mouseLook(ev)`**: Mouse input handling
- **`renderAllShapes()`**: Render complete 3D scene
- **`drawMap()`**: Create terrain and environment
- **`bee()`**: Render animated bee character

### `Camera.js`
- **`Camera` class**: First-person camera implementation
- **`moveForward()`**: Move camera forward
- **`moveBackwards()`**: Move camera backward
- **`moveLeft()`**: Strafe camera left
- **`moveRight()`**: Strafe camera right
- **`panLeft()`**: Rotate camera left
- **`panRight()`**: Rotate camera right
- **`panUp()`**: Rotate camera up
- **`panDown()`**: Rotate camera down

### `World.html`
- **Canvas Element**: WebGL 3D rendering surface
- **Control Instructions**: Keyboard and mouse controls
- **Performance Display**: Camera position and timing

## Algorithm Complexity

### Time Complexity
- **Camera Movement**: O(1) per movement operation
- **Matrix Calculations**: O(1) per transformation
- **Texture Sampling**: O(1) per texture lookup
- **Scene Rendering**: O(n) where n is number of objects

### Space Complexity
- **Camera State**: O(1) for camera position and orientation
- **Texture Storage**: O(1) per texture (fixed size)
- **Scene Objects**: O(n) for n objects in scene
- **Matrix Storage**: O(1) per transformation matrix

## Lessons Learned

### 3D Camera Systems
- **View Matrix**: Understanding camera positioning and orientation
- **First-Person Controls**: Implementing intuitive camera movement
- **Coordinate Systems**: Managing different coordinate spaces

### Texture Mapping
- **UV Coordinates**: Mapping texture coordinates to geometry
- **Texture Loading**: Asynchronous texture management
- **Multiple Textures**: Managing multiple texture units efficiently

### Interactive 3D Environments
- **Scene Management**: Organizing complex 3D scenes
- **User Interface**: Designing intuitive 3D controls
- **Performance Optimization**: Efficient rendering of textured objects

## Real-World Applications

### Game Development
- **First-Person Games**: Camera systems for immersive experiences
- **3D Environments**: Complex scene management and rendering
- **Interactive Graphics**: User-controlled 3D exploration

### Virtual Reality
- **VR Applications**: Camera systems for immersive environments
- **3D Navigation**: Interactive exploration of virtual spaces
- **Texture Mapping**: Realistic material rendering

### Architectural Visualization
- **3D Walkthroughs**: Interactive building exploration
- **Material Rendering**: Realistic texture mapping
- **Camera Systems**: Professional visualization tools

## References

### Core Concepts
- **3D Graphics**: Camera systems and projection matrices
- **Texture Mapping**: UV coordinates and texture sampling
- **Interactive Graphics**: User input and camera controls

### Technical Resources
- **OpenGL Camera**: 3D camera system implementation
- **Texture Mapping**: UV coordinate systems and sampling
- **WebGL Programming**: Advanced 3D graphics in browsers

---

*This assignment provides advanced 3D graphics programming skills, covering camera systems, texture mapping, and interactive 3D environments - essential knowledge for game development, virtual reality, and 3D visualization applications.* 