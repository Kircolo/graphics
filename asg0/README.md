# ASG0: Vector Operations and 2D Graphics Fundamentals

## Overview

This assignment introduces fundamental vector mathematics and 2D graphics programming using HTML5 Canvas. Students implement vector operations including addition, subtraction, scalar multiplication, normalization, and geometric calculations like angle between vectors and triangle area computation.

## Problem Statement

Create an interactive 2D graphics application that demonstrates vector operations through visual representation. The application allows users to input vector coordinates and perform various mathematical operations, displaying results both visually and numerically.

## Key Concepts

### Vector Mathematics
- **Vector Representation**: 2D vectors with x, y coordinates
- **Basic Operations**: Addition, subtraction, scalar multiplication/division
- **Advanced Operations**: Magnitude calculation, normalization
- **Geometric Applications**: Angle between vectors, triangle area computation

### 2D Graphics Programming
- **HTML5 Canvas**: Drawing context and coordinate system
- **Coordinate Transformation**: Converting screen coordinates to mathematical coordinates
- **Visual Representation**: Drawing vectors as directed line segments
- **Color Coding**: Different colors for different vector types and operations

### Interactive Programming
- **Event Handling**: Mouse and keyboard input processing
- **Real-time Updates**: Dynamic visualization of vector operations
- **User Interface**: Form controls for vector input and operation selection

## Architecture

### Core Components

#### Vector Operations (`asg0.js`)
```javascript
// Vector addition
v3.add(v2);

// Vector subtraction  
v3.sub(v2);

// Scalar multiplication
v3.mul(scalar);

// Magnitude calculation
v1.magnitude();

// Normalization
v3.normalize();
```

#### Drawing Functions
```javascript
function drawVector(v, color) {
  // Convert mathematical coordinates to screen coordinates
  // Draw directed line segment from origin to vector endpoint
}

function handleDrawEvent() {
  // Process user input and draw base vectors
}

function handleDrawOperationEvent() {
  // Perform selected operation and display result
}
```

#### Geometric Calculations
```javascript
function angleBetween(v1, v2) {
  // Calculate angle using dot product and magnitudes
  let dotProduct = Vector3.dot(v1, v2);
  let denominator = v1.magnitude() * v2.magnitude();
  return Math.acos(dotProduct/denominator) * (180/Math.PI);
}

function areaOfTriangle(v1, v2) {
  // Calculate area using cross product magnitude
  let crossProduct = Vector3.cross(v1, v2);
  return crossProduct.magnitude() / 2;
}
```

### File Structure
```
asg0/
├── asg0.js          # Main application logic
├── asg0.html        # HTML interface
└── lib/             # External libraries
    └── cuon-matrix-cse160.js  # Vector/matrix operations
```

## Build and Run Instructions

### Prerequisites
- Modern web browser with HTML5 Canvas support
- No additional dependencies required

### Running the Application
1. Open `asg0.html` in a web browser
2. Enter vector coordinates in the input fields
3. Select an operation from the dropdown menu
4. Click "Draw" to visualize the vectors
5. Click "Draw Operation" to perform the selected operation

### Usage Examples
- **Vector Addition**: Enter two vectors, select "add", see the sum vector in green
- **Angle Calculation**: Enter two vectors, select "angle", see the angle in degrees
- **Area Calculation**: Enter two vectors, select "area", see the triangle area

## File Guide

### `asg0.js`
- **`main()`**: Application initialization and event setup
- **`drawVector(v, color)`**: Draw a vector as a colored line segment
- **`handleDrawEvent()`**: Process user input and draw base vectors
- **`handleDrawOperationEvent()`**: Perform selected vector operation
- **`angleBetween(v1, v2)`**: Calculate angle between two vectors
- **`areaOfTriangle(v1, v2)`**: Calculate area of triangle formed by vectors

### `asg0.html`
- **Canvas Element**: 2D drawing surface for vector visualization
- **Input Fields**: Coordinate input for two vectors
- **Operation Selector**: Dropdown for choosing vector operations
- **Control Buttons**: Draw and operation execution buttons

### `lib/cuon-matrix-cse160.js`
- **Vector3 Class**: 3D vector implementation with mathematical operations
- **Matrix4 Class**: 4x4 matrix operations for transformations
- **Utility Functions**: Mathematical constants and helper functions

## Algorithm Complexity

### Time Complexity
- **Vector Operations**: O(1) for basic arithmetic operations
- **Drawing Operations**: O(1) per vector drawn
- **Geometric Calculations**: O(1) for angle and area computations

### Space Complexity
- **Vector Storage**: O(1) for storing vector coordinates
- **Canvas Rendering**: O(1) for drawing operations
- **Event Handling**: O(1) for input processing

## Lessons Learned

### Vector Mathematics
- **Coordinate Systems**: Understanding the relationship between mathematical and screen coordinates
- **Vector Operations**: Practical implementation of vector arithmetic
- **Geometric Applications**: Using vectors for angle and area calculations

### Graphics Programming
- **Canvas API**: Working with HTML5 Canvas for 2D graphics
- **Coordinate Transformation**: Converting between different coordinate systems
- **Visual Feedback**: Providing immediate visual results for mathematical operations

### Interactive Design
- **User Interface**: Designing intuitive controls for mathematical operations
- **Real-time Updates**: Providing immediate feedback for user actions
- **Error Handling**: Graceful handling of invalid inputs

## Real-World Applications

### Computer Graphics
- **Game Development**: Vector operations for movement and physics
- **Animation**: Vector-based character and object positioning
- **UI Design**: Vector graphics for scalable interface elements

### Scientific Computing
- **Physics Simulations**: Vector calculations for forces and motion
- **Engineering**: Structural analysis using vector mathematics
- **Data Visualization**: Vector-based plotting and graphing

### Educational Tools
- **Mathematics Education**: Interactive vector visualization
- **Physics Education**: Force and motion demonstrations
- **Computer Science**: Introduction to graphics programming

## References

### Core Concepts
- **Vector Mathematics**: Linear algebra fundamentals
- **HTML5 Canvas**: Web graphics programming
- **JavaScript Graphics**: Browser-based visualization

### Technical Resources
- **MDN Canvas API**: HTML5 Canvas documentation
- **Vector Mathematics**: Linear algebra textbooks and resources
- **JavaScript Graphics**: Web graphics programming guides

---

*This assignment provides a solid foundation in vector mathematics and 2D graphics programming, essential skills for computer graphics, game development, and scientific visualization applications.* 