# ASG2: 3D Transformations and Animated Character Modeling

## Overview

This assignment introduces 3D graphics programming with WebGL, focusing on transformation matrices, hierarchical modeling, and character animation. Students implement a blocky animal character with articulated limbs and wings, featuring real-time animation controls and interactive camera manipulation.

## Problem Statement

Create a 3D animated character using WebGL with hierarchical transformations. The character should have articulated body parts (legs, wings) that can be animated independently, with interactive controls for camera positioning and animation timing.

## Key Concepts

### 3D Transformations
- **Model Matrix**: Local transformations for individual objects
- **Global Rotation Matrix**: World-space camera rotation
- **Hierarchical Transformations**: Parent-child relationships between objects
- **Matrix Multiplication**: Combining multiple transformations

### Character Animation
- **Joint Hierarchies**: Articulated body part relationships
- **Keyframe Animation**: Smooth interpolation between poses
- **Real-time Animation**: Continuous motion using time-based functions
- **Interactive Controls**: User-controlled animation parameters

### 3D Graphics Pipeline
- **Vertex Transformation**: Applying model, view, and projection matrices
- **Depth Testing**: Proper 3D object ordering
- **Camera Control**: Interactive viewpoint manipulation
- **Animation Loop**: Continuous rendering with time updates

## Architecture

### Core Components

#### Shader Programs
```glsl
// Vertex Shader
attribute vec4 a_Position;
uniform mat4 u_ModelMatrix;
uniform mat4 u_GlobalRotateMatrix;
void main() {
  gl_Position = u_GlobalRotateMatrix * u_ModelMatrix * a_Position;
}

// Fragment Shader
precision mediump float;
uniform vec4 u_FragColor;
void main() {
  gl_FragColor = u_FragColor;
}
```

#### Character Structure
```javascript
// Global animation state
let g_globalAnglex = 0.0;
let g_globalAngley = 0.0;
let frontLeftSlider = 0.0;
let frontRightSlider = 0.0;
let midLeftSlider = 0.0;
let midRightSlider = 0.0;
let backLeftSlider = 0.0;
let backRightSlider = 0.0;
let g_wingAngle = 0.0;

// Animation flags
let g_frontLeftAnimation = false;
let g_frontRightAnimation = false;
let g_midLeftAnimation = false;
let g_midRightAnimation = false;
let g_backLeftAnimation = false;
let g_backRightAnimation = false;
let g_wingAnimation = false;
```

#### Animation System
```javascript
function updateAnimationAngles() {
  if (g_frontLeftAnimation) {
    frontLeftSlider = 30 * Math.sin(g_seconds);
  }
  if (g_frontRightAnimation) {
    frontRightSlider = 30 * Math.sin(g_seconds);
  }
  // ... similar for other limbs
  
  if (g_wingAnimation) {
    g_wingAngle = 20 * Math.sin(g_seconds * 2);
  }
}

function tick() {
  g_seconds = performance.now() / 1000.0 - g_startTime;
  updateAnimationAngles();
  renderAllShapes();
  requestAnimationFrame(tick);
}
```

#### Character Rendering
```javascript
function renderAllShapes() {
  // Clear canvas
  gl.clear(gl.COLOR_BUFFER_BIT | gl.DEPTH_BUFFER_BIT);
  
  // Draw body parts with transformations
  drawBody();
  drawLegs();
  drawWings();
}

function buildWing(zSide) {
  // Create wing geometry with proper transformations
  let wing = new Cube();
  wing.color = [0.8, 0.8, 0.8, 1.0];
  wing.matrix.translate(0, 0, zSide * 0.5);
  wing.matrix.rotate(g_wingAngle, 0, 0, 1);
  wing.matrix.scale(0.3, 0.6, 0.1);
  wing.render();
}
```

### File Structure
```
asg2/
├── BlockyAnimal.js      # Main 3D application
├── BlockyAnimal.html    # HTML interface
├── Triangle.js          # Triangle primitive
├── Cube.js             # Cube primitive
├── Circle.js           # Circle primitive
└── lib/                # WebGL utilities
    └── cuon-matrix-cse160.js
```

## Build and Run Instructions

### Prerequisites
- Modern web browser with WebGL support
- No additional dependencies required

### Running the Application
1. Open `BlockyAnimal.html` in a web browser
2. Use mouse to rotate the global view
3. Adjust individual limb angles using sliders
4. Enable/disable automatic animation
5. Shift+click to toggle wing animation

### Controls
- **Global Rotation**: Mouse drag to rotate camera view
- **Limb Controls**: Individual sliders for each leg
- **Animation Toggle**: "Animation On/Off" buttons
- **Wing Animation**: Shift+click to toggle wing flapping
- **Real-time Updates**: All changes update immediately

## File Guide

### `BlockyAnimal.js`
- **`main()`**: WebGL initialization and animation loop setup
- **`setupWebGL()`**: 3D context setup with depth testing
- **`connectVariablesToGLSL()`**: Shader variable binding
- **`tick()`**: Animation loop with time updates
- **`updateAnimationAngles()`**: Calculate animated joint angles
- **`renderAllShapes()`**: Render complete character
- **`buildWing(zSide)`**: Create wing geometry with transformations

### `Cube.js`
- **`Cube` class**: 3D cube primitive implementation
- **`render()`**: Draw cube using WebGL triangles
- **`matrix`**: Transformation matrix for positioning

### `BlockyAnimal.html`
- **Canvas Element**: WebGL 3D rendering surface
- **Control Panel**: Animation and limb angle controls
- **Performance Display**: Animation timing information

## Algorithm Complexity

### Time Complexity
- **Matrix Operations**: O(1) per transformation
- **Animation Updates**: O(1) per animated joint
- **Rendering**: O(n) where n is number of body parts
- **Coordinate Conversion**: O(1) per mouse event

### Space Complexity
- **Character Data**: O(1) for fixed character structure
- **Transformation Matrices**: O(1) per object
- **Animation State**: O(1) for animation parameters

## Lessons Learned

### 3D Graphics Programming
- **Transformation Hierarchies**: Understanding parent-child relationships
- **Matrix Mathematics**: Combining multiple transformations
- **Depth Buffer**: Proper 3D object ordering and rendering

### Animation Systems
- **Time-based Animation**: Using real-time for smooth motion
- **Keyframe Interpolation**: Smooth transitions between poses
- **Interactive Animation**: User-controlled motion parameters

### Character Modeling
- **Articulated Structures**: Building complex characters from simple parts
- **Joint Systems**: Creating realistic movement constraints
- **Modular Design**: Reusable components for character parts

## Real-World Applications

### Game Development
- **Character Animation**: Realistic character movement systems
- **3D Modeling**: Hierarchical object transformations
- **Interactive Graphics**: User-controlled camera and animation

### Computer Animation
- **Character Rigging**: Skeletal animation systems
- **Motion Control**: Real-time animation parameter adjustment
- **3D Visualization**: Interactive 3D scene exploration

### Educational Software
- **Anatomy Visualization**: Interactive 3D body models
- **Physics Simulations**: Animated mechanical systems
- **Engineering Design**: 3D model manipulation and animation

## References

### Core Concepts
- **3D Graphics**: Transformation matrices and coordinate systems
- **Computer Animation**: Keyframe and procedural animation
- **WebGL Programming**: 3D graphics in web browsers

### Technical Resources
- **OpenGL Transformations**: 3D graphics programming guides
- **Character Animation**: Skeletal and hierarchical animation
- **Matrix Mathematics**: Linear algebra for graphics

---

*This assignment provides essential 3D graphics programming skills, covering transformation hierarchies, character animation, and interactive 3D applications - fundamental knowledge for game development, computer animation, and 3D visualization.* 