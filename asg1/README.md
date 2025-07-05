# ASG1: WebGL Fundamentals and Interactive Shape Drawing

## Overview

This assignment introduces WebGL programming fundamentals, focusing on vertex and fragment shaders, interactive shape drawing, and real-time graphics rendering. Students implement a drawing application that allows users to create points, triangles, and circles with customizable colors and sizes.

## Problem Statement

Create an interactive WebGL application that enables users to draw various geometric shapes (points, triangles, circles) on a canvas. The application should support real-time color selection, size adjustment, and provide performance metrics for rendering operations.

## Key Concepts

### WebGL Fundamentals
- **Vertex Shaders**: GPU programs for vertex transformation and positioning
- **Fragment Shaders**: GPU programs for pixel coloring and effects
- **Attribute Variables**: Per-vertex data (position, color, size)
- **Uniform Variables**: Global shader parameters (color, size, transformation matrices)

### Graphics Pipeline
- **Vertex Processing**: Transform vertices using vertex shaders
- **Primitive Assembly**: Group vertices into geometric primitives
- **Rasterization**: Convert primitives to pixels
- **Fragment Processing**: Color pixels using fragment shaders

### Interactive Graphics
- **Mouse Input**: Coordinate conversion from screen to WebGL coordinates
- **Real-time Rendering**: Immediate visual feedback for user actions
- **Performance Monitoring**: Frame rate and rendering time measurement

## Architecture

### Core Components

#### Shader Programs
```glsl
// Vertex Shader
attribute vec4 a_Position;
uniform float u_Size;
void main() {
  gl_Position = a_Position;
  gl_PointSize = u_Size;
}

// Fragment Shader
precision mediump float;
uniform vec4 u_FragColor;
void main() {
  gl_FragColor = u_FragColor;
}
```

#### Shape Classes
```javascript
class Point {
  constructor() {
    this.type = POINT;
    this.position = [0.0, 0.0, 0.0];
    this.color = [1.0, 1.0, 1.0, 1.0];
    this.size = 5.0;
  }
  render() {
    // WebGL point rendering
  }
}

class Triangle {
  constructor() {
    this.type = TRIANGLE;
    this.vertices = [0.0, 0.5, 0.0, -0.25, -0.25, 0.0, 0.25, -0.25, 0.0];
  }
  render() {
    // WebGL triangle rendering
  }
}

class Circle {
  constructor() {
    this.type = CIRCLE;
    this.segments = 10;
  }
  render() {
    // WebGL circle rendering using triangles
  }
}
```

#### Interactive Features
```javascript
function click(ev) {
  [x, y] = convertCoordinatesEventToGl(ev);
  
  let shape;
  if (g_selectedType == POINT) {
    shape = new Point();
  } else if (g_selectedType == TRIANGLE) {
    shape = new Triangle();
  } else {
    shape = new Circle();
    shape.segments = g_segments;
  }
  
  shape.position = [x, y];
  shape.color = g_selectedColor.slice();
  shape.size = g_selectedSize;
  g_shapesList.push(shape);
  
  renderAllShapes();
}
```

### File Structure
```
asg1/
├── ColoredPoints.js      # Main WebGL application
├── ColoredPoints.html    # HTML interface
├── Point.js             # Point shape implementation
├── Triangle.js          # Triangle shape implementation
├── Circle.js            # Circle shape implementation
├── triangles.jpg        # Sample output image
└── lib/                 # WebGL utilities
    └── cuon-matrix-cse160.js
```

## Build and Run Instructions

### Prerequisites
- Modern web browser with WebGL support
- No additional dependencies required

### Running the Application
1. Open `ColoredPoints.html` in a web browser
2. Select shape type (Point, Triangle, Circle)
3. Adjust color using RGB sliders
4. Set size using the size slider
5. Click on canvas to draw shapes
6. Use "Clear" button to reset canvas
7. Use "Drawing" button to create a predefined scene

### Controls
- **Shape Selection**: Point, Triangle, Circle buttons
- **Color Control**: Red, Green, Blue sliders (0-100)
- **Size Control**: Size slider for shape dimensions
- **Circle Segments**: Segments slider for circle smoothness
- **Mouse Drawing**: Click to place shapes, drag for continuous drawing

## File Guide

### `ColoredPoints.js`
- **`main()`**: WebGL initialization and event setup
- **`setupWebGL()`**: Canvas and WebGL context setup
- **`connectVariablesToGLSL()`**: Shader variable binding
- **`click(ev)`**: Mouse click event handler
- **`renderAllShapes()`**: Render all shapes with performance monitoring
- **`drawPicture()`**: Create predefined mountain scene

### `Point.js`
- **`Point` class**: WebGL point rendering implementation
- **`render()`**: Draw point using `gl.POINTS`

### `Triangle.js`
- **`Triangle` class**: WebGL triangle rendering implementation
- **`render()`**: Draw triangle using `gl.TRIANGLES`

### `Circle.js`
- **`Circle` class**: WebGL circle rendering implementation
- **`render()`**: Draw circle using triangle approximation

### `ColoredPoints.html`
- **Canvas Element**: WebGL rendering surface
- **Control Panel**: Shape, color, and size controls
- **Performance Display**: Shape count, rendering time, FPS

## Algorithm Complexity

### Time Complexity
- **Shape Rendering**: O(1) per shape
- **Coordinate Conversion**: O(1) per mouse event
- **Color Updates**: O(1) per slider change
- **Scene Rendering**: O(n) where n is number of shapes

### Space Complexity
- **Shape Storage**: O(n) for n shapes in scene
- **Vertex Data**: O(1) per shape (fixed vertex count)
- **WebGL Buffers**: O(1) for vertex and color buffers

## Lessons Learned

### WebGL Programming
- **Shader Programming**: Writing vertex and fragment shaders
- **GPU Rendering**: Understanding the graphics pipeline
- **Performance Optimization**: Efficient rendering techniques

### Interactive Graphics
- **Event Handling**: Processing mouse and keyboard input
- **Coordinate Systems**: Converting between screen and WebGL coordinates
- **Real-time Feedback**: Providing immediate visual response

### Object-Oriented Design
- **Shape Hierarchy**: Organizing different shape types
- **Rendering Abstraction**: Common render interface for all shapes
- **State Management**: Maintaining application state across interactions

## Real-World Applications

### Computer Graphics
- **Game Development**: Interactive graphics and user interfaces
- **Digital Art**: Creative drawing and painting applications
- **Data Visualization**: Interactive charts and graphs

### Web Applications
- **Interactive Maps**: Geographic data visualization
- **Design Tools**: Web-based graphic design applications
- **Educational Software**: Interactive learning environments

### Performance Applications
- **Real-time Graphics**: High-performance rendering systems
- **Mobile Graphics**: Optimized rendering for mobile devices
- **VR/AR**: Immersive graphics applications

## References

### Core Concepts
- **WebGL Specification**: Official WebGL documentation
- **OpenGL Programming**: Graphics programming fundamentals
- **GPU Architecture**: Understanding parallel processing

### Technical Resources
- **WebGL Tutorials**: Learning WebGL programming
- **Shader Programming**: GLSL language reference
- **Graphics Performance**: Optimization techniques and best practices

---

*This assignment provides essential WebGL programming skills, covering shader development, interactive graphics, and performance optimization - fundamental knowledge for modern graphics programming and game development.* 