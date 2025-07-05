# ASG4: Lighting Systems and Advanced 3D Rendering

## Overview

This assignment introduces advanced 3D graphics concepts including lighting systems, normal mapping, and sophisticated rendering techniques. Students implement a 3D scene with dynamic lighting, material properties, and realistic rendering using WebGL shaders with normal vectors and lighting calculations.

## Problem Statement

Create an advanced 3D rendering system with dynamic lighting, normal mapping, and material properties. The scene should include multiple light sources, realistic surface shading, and interactive lighting controls. Implement both ambient and specular lighting with proper normal vector calculations.

## Key Concepts

### Lighting Systems
- **Ambient Lighting**: Base illumination from environment
- **Diffuse Lighting**: Surface reflection based on light direction
- **Specular Lighting**: Highlight reflection from light sources
- **Light Position**: Dynamic light source positioning
- **Material Properties**: Surface characteristics affecting light interaction

### Normal Mapping
- **Normal Vectors**: Surface orientation for lighting calculations
- **Normal Matrix**: Transformation of normals with object transformations
- **Normal Interpolation**: Smooth normal calculations across surfaces
- **Lighting Calculations**: Using normals for realistic shading

### Advanced Shading
- **Phong Lighting Model**: Complete lighting equation implementation
- **Light Vector Calculation**: Direction from surface to light source
- **View Vector**: Direction from surface to camera
- **Reflection Vector**: Calculated reflection for specular highlights

## Architecture

### Core Components

#### Advanced Shader Programs
```glsl
// Vertex Shader with Normal Vectors
attribute vec4 a_Position;
attribute vec2 a_UV;
attribute vec3 a_Normal;
varying vec2 v_UV;
varying vec3 v_Normal;
varying vec4 v_VertPos;
uniform mat4 u_ModelMatrix;
uniform mat4 u_NormalMatrix;
uniform mat4 u_ViewMatrix;
uniform mat4 u_ProjectionMatrix;
void main() {
  gl_Position = u_ProjectionMatrix * u_ViewMatrix * u_ModelMatrix * a_Position;
  v_UV = a_UV;
  v_Normal = normalize(vec3(u_NormalMatrix * vec4(a_Normal, 1)));
  v_VertPos = u_ModelMatrix * a_Position;
}

// Fragment Shader with Complete Lighting
varying vec2 v_UV;
varying vec3 v_Normal;
varying vec4 v_VertPos;
uniform vec3 u_lightPos;
uniform vec3 u_cameraPos;
uniform bool u_lightOn;
void main() {
  vec3 lightVector = u_lightPos - vec3(v_VertPos);
  float r = length(lightVector);
  
  // N dot L
  vec3 L = normalize(lightVector);
  vec3 N = normalize(v_Normal);
  float nDotL = max(dot(N, L), 0.0);
  
  // Reflection
  vec3 R = reflect(-L, N);
  
  // Eye
  vec3 E = normalize(u_cameraPos - vec3(v_VertPos));
  
  // Specular
  float specular = pow(max(dot(R, E), 0.0), 64.0) * 0.8;
  
  vec3 diffuse = vec3(1.0, 1.0, 0.9) * vec3(gl_FragColor) * nDotL * 0.7;
  vec3 ambient = vec3(gl_FragColor) * 0.2;
  
  if(u_lightOn) {
    gl_FragColor = vec4(diffuse + ambient + specular, 1.0);
  }
}
```

#### Lighting System
```javascript
// Light position and properties
let u_lightPos;
let u_cameraPos;
let u_lightOn;

// Lighting calculations
function calculateLighting(vertexPos, normal, baseColor) {
  let lightVector = u_lightPos.sub(vertexPos);
  let distance = lightVector.length();
  
  // Normalize vectors
  let L = lightVector.normalize();
  let N = normal.normalize();
  
  // Diffuse calculation
  let nDotL = Math.max(Vector3.dot(N, L), 0.0);
  let diffuse = baseColor.mul(nDotL * 0.7);
  
  // Ambient calculation
  let ambient = baseColor.mul(0.2);
  
  // Specular calculation
  let R = Vector3.reflect(L.negate(), N);
  let E = u_cameraPos.sub(vertexPos).normalize();
  let specular = Math.pow(Math.max(Vector3.dot(R, E), 0.0), 64.0) * 0.8;
  
  return diffuse.add(ambient).add(specular);
}
```

#### Normal Matrix Calculation
```javascript
function calculateNormalMatrix(modelMatrix) {
  // Extract 3x3 rotation/scale matrix
  let normalMatrix = new Matrix4();
  normalMatrix.elements = modelMatrix.elements.slice();
  
  // Invert and transpose for normal transformation
  normalMatrix.invert();
  normalMatrix.transpose();
  
  return normalMatrix;
}

// Pass normal matrix to shader
gl.uniformMatrix4fv(u_NormalMatrix, false, normalMatrix.elements);
```

#### Interactive Lighting Controls
```javascript
function addActionsForHtmlUI() {
  // Light position controls
  document.getElementById('lightX').addEventListener('mousemove', function() {
    g_lightPos[0] = this.value;
    renderAllShapes();
  });
  document.getElementById('lightY').addEventListener('mousemove', function() {
    g_lightPos[1] = this.value;
    renderAllShapes();
  });
  document.getElementById('lightZ').addEventListener('mousemove', function() {
    g_lightPos[2] = this.value;
    renderAllShapes();
  });
  
  // Light toggle
  document.getElementById('lightOn').onclick = function() {
    g_lightOn = true;
    renderAllShapes();
  };
  document.getElementById('lightOff').onclick = function() {
    g_lightOn = false;
    renderAllShapes();
  };
}
```

### File Structure
```
asg4/
├── World.js             # Main 3D application with lighting
├── World.html           # HTML interface with lighting controls
├── Camera.js            # Camera system implementation
├── Triangle.js          # Triangle primitive with normals
├── Cube.js             # Cube primitive with normals
├── Sphere.js           # Sphere primitive with normals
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
4. Adjust light position using sliders
5. Toggle lighting on/off to see effects
6. Explore the 3D environment with dynamic lighting

### Controls
- **W/A/S/D**: Forward/Left/Backward/Right movement
- **Q/E**: Left/Right panning
- **Mouse**: Look around (first-person camera)
- **Light Position**: X, Y, Z sliders for light source
- **Light Toggle**: On/Off buttons for lighting effects
- **Real-time Updates**: All lighting changes update immediately

## File Guide

### `World.js`
- **`main()`**: WebGL initialization and lighting setup
- **`setupWebGL()`**: 3D context setup with depth testing
- **`connectVariablesToGLSL()`**: Shader variable binding including lighting
- **`initTextures()`**: Texture loading and initialization
- **`keydown(ev)`**: Keyboard input handling
- **`mouseLook(ev)`**: Mouse input handling
- **`renderAllShapes()`**: Render complete 3D scene with lighting
- **`drawMap()`**: Create terrain and environment with lighting
- **`bee()`**: Render animated bee character with lighting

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

### `Sphere.js`
- **`Sphere` class**: Sphere primitive with normal vectors
- **`render()`**: Draw sphere using WebGL triangles
- **`generateNormals()`**: Calculate normal vectors for lighting

### `World.html`
- **Canvas Element**: WebGL 3D rendering surface
- **Lighting Controls**: Light position and toggle controls
- **Performance Display**: Camera position and timing

## Algorithm Complexity

### Time Complexity
- **Lighting Calculations**: O(1) per vertex
- **Normal Matrix**: O(1) per object transformation
- **Shader Operations**: O(1) per fragment
- **Scene Rendering**: O(n) where n is number of objects

### Space Complexity
- **Lighting State**: O(1) for light position and properties
- **Normal Vectors**: O(n) for n vertices
- **Shader Uniforms**: O(1) for lighting parameters
- **Matrix Storage**: O(1) per transformation matrix

## Lessons Learned

### Advanced Lighting Systems
- **Phong Lighting Model**: Complete lighting equation implementation
- **Normal Vectors**: Understanding surface orientation for lighting
- **Light Types**: Ambient, diffuse, and specular lighting components

### Shader Programming
- **Vertex Attributes**: Passing normal vectors to shaders
- **Uniform Variables**: Managing lighting parameters
- **Fragment Shaders**: Complex lighting calculations in GPU

### 3D Graphics Optimization
- **Normal Matrix**: Proper normal transformation with object transforms
- **Lighting Efficiency**: Optimized lighting calculations
- **Real-time Rendering**: Performance considerations for lighting

## Real-World Applications

### Game Development
- **Realistic Lighting**: Dynamic lighting for immersive games
- **Material Systems**: Different surface properties and appearances
- **Performance Graphics**: Optimized lighting for real-time rendering

### Architectural Visualization
- **Lighting Design**: Realistic lighting for architectural presentations
- **Material Rendering**: Accurate surface properties and textures
- **Interactive Design**: Real-time lighting adjustments

### Film and Animation
- **Lighting Systems**: Professional lighting for 3D animation
- **Material Properties**: Realistic surface characteristics
- **Rendering Quality**: High-quality lighting for visual effects

## References

### Core Concepts
- **Computer Graphics**: Lighting models and rendering techniques
- **Shader Programming**: Advanced GPU programming
- **3D Graphics**: Normal vectors and lighting calculations

### Technical Resources
- **OpenGL Lighting**: Advanced lighting system implementation
- **Shader Programming**: GLSL language and GPU programming
- **Computer Graphics**: Lighting models and rendering algorithms

---

*This assignment provides advanced 3D graphics programming skills, covering lighting systems, normal mapping, and sophisticated rendering techniques - essential knowledge for professional graphics programming, game development, and 3D visualization applications.* 