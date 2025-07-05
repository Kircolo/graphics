# CSE 160: Computer Graphics - Complete Course Portfolio

## Overview

This repository contains my complete work for **CSE 160: Computer Graphics**, a comprehensive course covering fundamental graphics programming concepts from 2D vector operations to advanced 3D rendering techniques. The course provides hands-on experience with WebGL, Three.js, and modern graphics programming through progressive assignments that build from basic concepts to professional-level applications.

## Course Structure

### 📚 Programming Assignments (ASG0-ASG5)
Comprehensive assignments demonstrating progressive graphics programming skills:

- **ASG0**: Vector Operations and 2D Graphics - Interactive vector mathematics with HTML5 Canvas
- **ASG1**: WebGL Fundamentals - Basic WebGL programming with vertex/fragment shaders
- **ASG2**: 3D Transformations - Hierarchical modeling and character animation
- **ASG3**: Camera Systems and Texture Mapping - First-person navigation and texture mapping
- **ASG4**: Lighting Systems - Advanced lighting with normal mapping and Phong model
- **ASG5**: Three.js Framework - Professional 3D scene management with model loading

### 🎓 Key Learning Progression
Progressive skill development from basic to advanced graphics concepts:

- **2D Graphics**: Vector mathematics, coordinate systems, and interactive drawing
- **WebGL Fundamentals**: Shader programming, GPU rendering, and graphics pipeline
- **3D Transformations**: Matrix operations, hierarchical modeling, and animation
- **Advanced Rendering**: Camera systems, texture mapping, and lighting
- **Professional Development**: Three.js framework and modern graphics programming

## Key Learning Outcomes

### 🖥️ Graphics Programming Fundamentals
- **Vector Mathematics**: 2D vector operations, coordinate transformations, and geometric calculations
- **WebGL Programming**: Vertex and fragment shaders, GPU rendering, and graphics pipeline
- **3D Graphics**: Transformation matrices, hierarchical modeling, and camera systems
- **Advanced Rendering**: Lighting models, texture mapping, and normal vectors

### 🎨 Interactive Graphics Development
- **User Interface Design**: Intuitive controls for graphics applications
- **Real-time Rendering**: Performance optimization and smooth animation
- **Event Handling**: Mouse and keyboard input processing for interactive graphics
- **Visual Feedback**: Immediate response to user actions and parameter changes

### 🌐 Modern Web Graphics
- **WebGL Programming**: Hardware-accelerated graphics in web browsers
- **Three.js Framework**: Professional 3D graphics development
- **Model Loading**: External 3D model integration and management
- **Scene Management**: Complex 3D environment organization

### 🔧 Professional Development Skills
- **Performance Optimization**: Efficient rendering techniques and GPU utilization
- **Code Organization**: Modular design and reusable graphics components
- **Debugging Tools**: Graphics debugging and performance profiling
- **Modern JavaScript**: ES6 modules and contemporary web development

## Technical Skills Demonstrated

### Programming Languages & Tools
- **JavaScript**: Modern ES6+ programming with modules and async/await
- **WebGL**: Low-level graphics programming with shaders
- **Three.js**: Professional 3D graphics framework
- **HTML5 Canvas**: 2D graphics programming and rendering

### Graphics Technologies
- **Shader Programming**: GLSL vertex and fragment shaders
- **3D Mathematics**: Vector operations, matrix transformations, and coordinate systems
- **Texture Mapping**: UV coordinates, texture loading, and material systems
- **Lighting Models**: Ambient, diffuse, and specular lighting calculations

### Development Tools & Frameworks
- **WebGL Debugging**: Graphics debugging tools and performance profiling
- **Three.js Ecosystem**: Loaders, controls, and GUI systems
- **Modern Build Tools**: Module systems and development workflows
- **Version Control**: Professional code management and collaboration

## Project Highlights

### 🚀 Advanced 3D Scene Management (ASG5)
- Implemented complex 3D scene with loaded X-Wing models
- Integrated Three.js framework with professional lighting systems
- Created interactive GUI controls for camera and lighting parameters
- Demonstrated advanced scene management and model instancing

### 💡 Advanced Lighting Systems (ASG4)
- Implemented complete Phong lighting model with normal mapping
- Created dynamic lighting with ambient, diffuse, and specular components
- Developed interactive lighting controls and real-time parameter adjustment
- Applied advanced shader programming techniques for realistic rendering

### 🎮 Interactive 3D Environment (ASG3)
- Built first-person camera system with mouse and keyboard controls
- Implemented texture mapping with multiple texture units
- Created complex 3D scene with skybox, terrain, and animated characters
- Developed intuitive navigation and scene exploration

### 🎭 Character Animation (ASG2)
- Designed articulated character with hierarchical transformations
- Implemented real-time animation with time-based motion
- Created interactive controls for character posing and animation
- Applied 3D transformation matrices and joint hierarchies

### 🎨 WebGL Fundamentals (ASG1)
- Developed interactive shape drawing with WebGL
- Implemented vertex and fragment shaders for custom rendering
- Created real-time color and size controls for graphics objects
- Applied object-oriented design for shape management

### 📐 Vector Mathematics (ASG0)
- Built interactive vector operations with visual feedback
- Implemented geometric calculations (angles, areas, magnitudes)
- Created coordinate transformation systems for 2D graphics
- Applied mathematical concepts to practical graphics programming

## Code Quality & Best Practices

### Robustness & Error Handling
- Comprehensive error checking for WebGL operations and shader compilation
- Graceful handling of texture loading failures and missing resources
- Proper resource cleanup and memory management
- Validation of user input and parameter bounds

### Performance & Optimization
- Efficient shader programs and GPU utilization
- Optimized rendering loops and frame rate management
- Smart object culling and level-of-detail systems
- Memory-efficient texture and geometry management

### Maintainability & Documentation
- Clean, well-documented code with clear function and variable names
- Comprehensive README files explaining concepts, implementation, and usage
- Professional documentation suitable for technical interviews and portfolios
- Modular design with reusable graphics components

## Real-World Applications

### Industry-Relevant Skills
- **Game Development**: 3D graphics, animation, and interactive environments
- **Web Applications**: Modern web graphics and 3D visualization
- **Architectural Visualization**: 3D modeling and interactive walkthroughs
- **Data Visualization**: Interactive charts and 3D data representation

### Career Preparation
- **Graphics Programming**: Professional graphics development skills
- **Web Development**: Modern web graphics and 3D applications
- **Software Engineering**: Performance optimization and system design
- **Creative Technology**: Interactive media and digital art applications

## Repository Organization

```
graphics/
├── asg0/              # Vector operations and 2D graphics
│   ├── asg0.js        # Main application logic
│   ├── asg0.html      # HTML interface
│   └── lib/           # Vector/matrix utilities
├── asg1/              # WebGL fundamentals
│   ├── ColoredPoints.js    # Main WebGL application
│   ├── ColoredPoints.html  # HTML interface
│   ├── Point.js       # Point shape implementation
│   ├── Triangle.js    # Triangle shape implementation
│   ├── Circle.js      # Circle shape implementation
│   └── lib/           # WebGL utilities
├── asg2/              # 3D transformations and animation
│   ├── BlockyAnimal.js     # Main 3D application
│   ├── BlockyAnimal.html   # HTML interface
│   ├── Triangle.js    # Triangle primitive
│   ├── Cube.js        # Cube primitive
│   ├── Circle.js      # Circle primitive
│   └── lib/           # WebGL utilities
├── asg3/              # Camera systems and texture mapping
│   ├── World.js       # Main 3D application
│   ├── World.html     # HTML interface
│   ├── Camera.js      # Camera system implementation
│   ├── Triangle.js    # Triangle primitive with UV
│   ├── Cube.js        # Cube primitive with UV
│   ├── Circle.js      # Circle primitive
│   ├── img/           # Texture images
│   └── lib/           # WebGL utilities
├── asg4/              # Lighting systems and advanced rendering
│   ├── World.js       # Main 3D application with lighting
│   ├── World.html     # HTML interface with lighting controls
│   ├── Camera.js      # Camera system implementation
│   ├── Triangle.js    # Triangle primitive with normals
│   ├── Cube.js        # Cube primitive with normals
│   ├── Sphere.js      # Sphere primitive with normals
│   ├── Circle.js      # Circle primitive
│   ├── img/           # Texture images
│   └── lib/           # WebGL utilities
├── asg5/              # Three.js framework and advanced scene management
│   ├── asg5.js        # Main Three.js application
│   ├── asg5.html      # HTML interface
│   ├── textures/      # 3D models and textures
│   │   ├── xwing.obj  # X-Wing 3D model
│   │   ├── xwing.mtl  # X-Wing material definitions
│   │   ├── sky2.jpg   # Skybox texture
│   │   └── grass.jpg  # Ground texture
│   └── lib/           # Three.js libraries
├── lib/               # Shared libraries
│   ├── cuon-matrix-cse160.js  # Vector/matrix operations
│   └── vectorTests.html       # Vector testing utilities
├── index.html         # Course overview page
└── README.md          # This file
```

## Getting Started

### Prerequisites
- **Web Browser**: Modern browser with WebGL support (Chrome, Firefox, Safari, Edge)
- **Local Server**: For ASG5 (Three.js model loading requires HTTP server)
- **No Additional Dependencies**: All libraries included in project

### Quick Start
```bash
# Clone the repository
git clone <repository-url>
cd graphics

# Run a simple assignment (ASG0-ASG4)
cd asg0
# Open asg0.html in web browser

# Run advanced assignment (ASG5 requires local server)
cd ../asg5
python -m http.server 8000  # or any local server
# Open http://localhost:8000/asg5.html in web browser
```

### Development Setup
```bash
# For ASG5 development (Three.js with modules)
cd asg5
python -m http.server 8000
# Navigate to http://localhost:8000/asg5.html
```

## Assessment & Evaluation

### Programming Assignments (80% of grade)
- **ASG0-ASG5**: Progressive assignments demonstrating skill development
- **Code Quality**: Correctness, performance, maintainability, and robustness
- **Documentation**: Professional README files explaining concepts and implementation
- **Testing**: Comprehensive testing and validation of functionality

### Technical Skills (20% of grade)
- **Graphics Programming**: WebGL, Three.js, and modern graphics techniques
- **Performance Optimization**: Efficient rendering and GPU utilization
- **Interactive Design**: User-friendly controls and real-time feedback
- **Professional Development**: Modern JavaScript and web development practices

## References & Resources

### Core Textbooks
- **WebGL Programming Guide** (Kronos Group) - WebGL fundamentals and best practices
- **Three.js Documentation** - Official Three.js framework guide
- **Real-Time Rendering** (Akenine-Möller) - Advanced graphics programming
- **OpenGL Programming Guide** (OpenGL Architecture Review Board) - Graphics programming fundamentals

### Online Resources
- **WebGL Fundamentals** - Comprehensive WebGL tutorials and examples
- **Three.js Examples** - Official Three.js examples and tutorials
- **MDN WebGL** - WebGL documentation and browser compatibility
- **Shader Programming** - GLSL language reference and examples

### Development Tools
- **WebGL Inspector** - Graphics debugging and performance analysis
- **Three.js Editor** - Visual Three.js scene editor
- **Browser DevTools** - WebGL debugging and performance profiling
- **Shader Playground** - Online shader development and testing

## Conclusion

This course provides a comprehensive foundation in computer graphics programming, covering essential concepts from basic vector mathematics to advanced 3D rendering techniques. The hands-on programming assignments, progressive skill development, and modern graphics technologies prepare students for professional graphics development, game programming, and interactive web applications.

The progressive learning approach ensures that each assignment builds upon previous concepts, creating a solid understanding of how to design, implement, and optimize graphics applications. The professional documentation and code quality standards prepare students for industry-level graphics programming and technical interviews.

---

*This repository represents a complete portfolio of computer graphics programming work, demonstrating proficiency in WebGL, Three.js, modern graphics programming, and interactive 3D applications. All code is thoroughly documented and tested, suitable for technical interviews and professional graphics development.*
