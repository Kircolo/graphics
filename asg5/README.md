# ASG5: Three.js Framework and Advanced 3D Scene Management

## Overview

This assignment introduces the Three.js framework for advanced 3D graphics programming, focusing on 3D model loading, scene management, and professional 3D application development. Students implement a complex 3D scene with loaded models, advanced lighting, and interactive controls using modern web graphics technologies.

## Problem Statement

Create a sophisticated 3D application using Three.js that demonstrates advanced scene management, 3D model loading, and professional graphics programming techniques. The application should include loaded 3D models, multiple light sources, interactive controls, and a comprehensive scene with proper material and texture management.

## Key Concepts

### Three.js Framework
- **Scene Management**: Organizing 3D objects and environments
- **Camera Systems**: Perspective and orthographic camera implementations
- **Renderer Configuration**: WebGL renderer setup and optimization
- **Material Systems**: Advanced material properties and shaders

### 3D Model Loading
- **OBJ File Format**: Loading 3D geometry from external files
- **MTL Material Files**: Loading material definitions and textures
- **Model Positioning**: Placing and transforming loaded models
- **Model Instancing**: Creating multiple instances of loaded models

### Advanced Lighting
- **Hemisphere Lighting**: Environment-based lighting simulation
- **Directional Lighting**: Sun-like directional light sources
- **Light Helpers**: Visual debugging tools for lighting setup
- **Interactive Lighting**: Real-time light parameter adjustment

### Scene Management
- **Object Hierarchies**: Parent-child relationships in 3D scenes
- **Spatial Organization**: Efficient object placement and management
- **Performance Optimization**: LOD systems and culling techniques
- **Interactive Controls**: GUI systems for scene manipulation

## Architecture

### Core Components

#### Three.js Application Structure
```javascript
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import { OBJLoader } from 'three/addons/loaders/OBJLoader.js';
import { MTLLoader } from 'three/addons/loaders/MTLLoader.js';
import { GUI } from 'three/addons/libs/lil-gui.module.min.js';

function main() {
  // Renderer setup
  const canvas = document.querySelector('#c');
  const renderer = new THREE.WebGLRenderer({ antialias: true, canvas });
  renderer.outputEncoding = THREE.sRGBEncoding;
  
  // Camera setup
  const camera = new THREE.PerspectiveCamera(45, 2, 0.1, 200);
  camera.position.set(0, 10, 20);
  
  // Controls setup
  const controls = new OrbitControls(camera, canvas);
  controls.target.set(0, 5, 0);
  controls.update();
  
  // Scene setup
  const scene = new THREE.Scene();
}
```

#### 3D Model Loading System
```javascript
// Load X-Wing model with materials
const mtlLoader = new MTLLoader();
mtlLoader.load('textures/xwing.mtl', (mtl) => {
  mtl.preload();
  const objLoader = new OBJLoader();
  objLoader.setMaterials(mtl);
  
  objLoader.load('textures/xwing.obj', (root) => {
    root.scale.setScalar(8);
    root.rotation.y = Math.PI / 2;
    root.position.set(0, 2, -2);
    
    // Create multiple instances
    const spotCount = 3;
    const wallCount = 10;
    const blockSize = 2;
    const gapBlocks = 4;
    const spotSpacing = wallCount * blockSize + gapBlocks * blockSize;
    
    for (let s = 0; s < spotCount; s++) {
      const ship = root.clone(true);
      const centerX = (s - (spotCount - 1) / 2) * spotSpacing;
      ship.position.x = centerX;
      scene.add(ship);
    }
  });
});
```

#### Advanced Lighting System
```javascript
// Hemisphere lighting for environment
const hemiLight = new THREE.HemisphereLight(0xB1E1FF, 0xB97A20, 1);
scene.add(hemiLight);

// Directional lighting for sun effect
const dirLight = new THREE.DirectionalLight(0xffffff, 3.0);
dirLight.position.set(0, 10, 0);
dirLight.target.position.set(0, 0, 0);
scene.add(dirLight);
scene.add(dirLight.target);

// Light helpers for debugging
const dirLightHelper = new THREE.DirectionalLightHelper(dirLight, 2, 0xff0000);
scene.add(dirLightHelper);
```

#### Interactive GUI System
```javascript
// GUI setup for interactive controls
const gui = new GUI();

// Camera controls
const camFolder = gui.addFolder('Camera');
camFolder.add(camera, 'fov', 1, 180)
        .name('Camera FOV')
        .onChange(updateCamera);

// Lighting controls
const hemiFolder = gui.addFolder('Hemisphere Lighting');
hemiFolder.addColor(new ColorGUIHelper(hemiLight, 'color'), 'value')
        .name('Sky Color');
hemiFolder.addColor(new ColorGUIHelper(hemiLight, 'groundColor'), 'value')
        .name('Ground Color');
hemiFolder.add(hemiLight, 'intensity', 0, 5, 0.01)
        .name('Intensity');
```

#### Scene Construction
```javascript
// Skybox setup
const loader = new THREE.TextureLoader();
loader.load('textures/sky2.jpg', (tx) => {
  tx.mapping = THREE.EquirectangularReflectionMapping;
  tx.encoding = THREE.sRGBEncoding;
  scene.background = tx;
  scene.environment = tx;
});

// Ground plane with texture
const size = 100;
const tx = loader.load('textures/grass.jpg');
tx.colorSpace = THREE.SRGBColorSpace;
tx.wrapS = THREE.RepeatWrapping;
tx.wrapT = THREE.RepeatWrapping;
tx.repeat.set(size / 2, size / 2);

const geo = new THREE.PlaneGeometry(size, size);
const mat = new THREE.MeshPhongMaterial({ map: tx, side: THREE.DoubleSide });
const mesh = new THREE.Mesh(geo, mat);
mesh.rotation.x = -Math.PI / 2;
scene.add(mesh);
```

### File Structure
```
asg5/
├── asg5.js             # Main Three.js application
├── asg5.html           # HTML interface
├── textures/           # 3D models and textures
│   ├── xwing.obj      # X-Wing 3D model
│   ├── xwing.mtl      # X-Wing material definitions
│   ├── sky2.jpg       # Skybox texture
│   └── grass.jpg      # Ground texture
└── lib/                # Three.js libraries
    └── three.js        # Three.js framework
```

## Build and Run Instructions

### Prerequisites
- Modern web browser with WebGL support
- Local web server (for loading external files)
- Three.js framework

### Running the Application
1. Start a local web server in the project directory
2. Open `asg5.html` in a web browser
3. Use mouse to orbit around the scene
4. Adjust camera and lighting parameters using GUI controls
5. Explore the 3D environment with loaded models

### Controls
- **Mouse Orbit**: Left-click and drag to rotate camera
- **Mouse Pan**: Right-click and drag to pan camera
- **Mouse Zoom**: Scroll wheel to zoom in/out
- **GUI Controls**: Interactive panels for camera and lighting adjustment
- **Real-time Updates**: All changes update immediately

## File Guide

### `asg5.js`
- **`main()`**: Three.js application initialization
- **`updateCamera()`**: Camera parameter updates
- **`resizeRendererToDisplaySize()`**: Responsive canvas sizing
- **`render(time)`**: Main rendering loop
- **Model Loading**: OBJ and MTL file loading systems
- **Scene Setup**: Complete 3D environment construction

### `asg5.html`
- **Canvas Element**: Three.js rendering surface
- **GUI Integration**: Interactive control panels
- **Performance Display**: Rendering statistics

### `textures/`
- **X-Wing Model**: Complete 3D model with materials
- **Skybox Texture**: Environment background
- **Ground Texture**: Terrain surface material

## Algorithm Complexity

### Time Complexity
- **Model Loading**: O(n) where n is model complexity
- **Scene Rendering**: O(n) where n is number of objects
- **GUI Updates**: O(1) per parameter change
- **Lighting Calculations**: O(n) where n is number of lights

### Space Complexity
- **3D Models**: O(n) where n is model vertex count
- **Scene Objects**: O(n) where n is number of objects
- **Texture Storage**: O(1) per texture (fixed size)
- **GUI State**: O(1) for control parameters

## Lessons Learned

### Three.js Framework
- **Scene Graph**: Understanding 3D object hierarchies
- **Material Systems**: Advanced material properties and shaders
- **Loader Systems**: Efficient 3D model loading and management

### Professional Graphics Programming
- **Performance Optimization**: Efficient rendering techniques
- **Interactive Controls**: User-friendly 3D manipulation
- **Scene Management**: Complex 3D environment organization

### Modern Web Graphics
- **ES6 Modules**: Modern JavaScript module systems
- **WebGL Optimization**: Advanced graphics performance
- **GUI Integration**: Professional user interface design

## Real-World Applications

### Game Development
- **3D Game Engines**: Professional game development frameworks
- **Model Loading**: Efficient 3D asset management
- **Interactive Graphics**: User-controlled 3D environments

### Architectural Visualization
- **3D Walkthroughs**: Interactive building exploration
- **Model Import**: Professional 3D model integration
- **Lighting Design**: Realistic architectural lighting

### Film and Animation
- **3D Animation**: Professional animation tools
- **Scene Management**: Complex 3D scene organization
- **Rendering Systems**: High-quality graphics production

## References

### Core Concepts
- **Three.js Documentation**: Official Three.js framework guide
- **3D Graphics**: Advanced 3D graphics programming
- **WebGL Programming**: Modern web graphics development

### Technical Resources
- **Three.js Examples**: Official Three.js examples and tutorials
- **3D Model Formats**: OBJ and MTL file specifications
- **Web Graphics**: Modern web graphics programming

---

*This assignment provides professional 3D graphics programming skills using the Three.js framework, covering advanced scene management, 3D model loading, and modern web graphics development - essential knowledge for professional game development, architectural visualization, and 3D web applications.* 