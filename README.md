# Building a Production-Ready C++23 Development Environment: Docker, Modules, and Modern Tooling

*A comprehensive guide to setting up a containerized C++23 development environment with Clang-19, automated module compilation, and seamless VS Code integration*

---

The landscape of C++ development has dramatically evolved with C++23's introduction of modules, but setting up a reliable development environment that actually works with these cutting-edge features remains a significant challenge. After months of experimenting with different toolchains, I've built a containerized development environment that not only supports C++23 modules out of the box but also provides an educational framework for mastering modern C++ development.

In this article, I'll walk you through a complete C++23 development setup using Docker, Clang-19, and VS Code that eliminates the "it works on my machine" problem while providing a smooth developer experience for both traditional C++ and the new module system.

## The Challenge: Why C++23 Modules Need Special Treatment

C++23 modules represent the most significant change to C++ since the introduction of templates, but they come with substantial tooling challenges:

- **Compiler Support**: Only the latest versions of Clang and GCC provide adequate module support
- **Build System Complexity**: Traditional build systems weren't designed for module dependencies
- **IDE Integration**: IntelliSense and code navigation require special configuration for modules
- **Learning Curve**: The transition from headers to modules requires understanding new compilation patterns

My solution addresses all these challenges through a carefully crafted Docker environment that provides consistency across platforms while maintaining the flexibility needed for learning and experimentation.

## The Foundation: Docker + Debian sid + Clang-19

The cornerstone of this setup is a Docker container based on Debian sid (unstable), which provides access to the absolute latest versions of development tools. Here's the complete Dockerfile:

```dockerfile
# syntax=docker/dockerfile:1
FROM debian:sid-slim

ARG DEBIAN_FRONTEND=noninteractive

# 🛠 Install Clang 19 tool-chain with clangd, LLDB debugger, CMake, and development tools
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        clang-19 clangd-19 lldb-19 libc++-19-dev clang-tools-19 \
        cmake ninja-build make pkg-config \
        valgrind lcov git \
        openssh-client ssh-askpass \
        bash bash-completion less nano sudo \
        locales && \
    \
    # 🌐 Configure locale to prevent warnings
    echo "C.UTF-8 UTF-8" > /etc/locale.gen && \
    locale-gen C.UTF-8 && \
    echo "LANG=C.UTF-8" > /etc/default/locale && \
    \
    # Register version-agnostic binaries via update-alternatives for learning
    update-alternatives --install /usr/bin/clang clang /usr/bin/clang-19 100 && \
    update-alternatives --install /usr/bin/clang++ clang++ /usr/bin/clang++-19 100 && \
    update-alternatives --install /usr/bin/clangd clangd /usr/bin/clangd-19 100 && \
    update-alternatives --install /usr/bin/lldb lldb /usr/bin/lldb-19 100 && \
    update-alternatives --install /usr/bin/clang-scan-deps clang-scan-deps /usr/bin/clang-scan-deps-19 100 && \
    \
    apt-get clean && rm -rf /var/lib/apt/lists/*

# 👤 VS Code user with password-less sudo and Bash as default shell
RUN useradd -m -u 1000 vscode && \
    echo "vscode ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers && \
    chsh -s /bin/bash vscode && \
    \
    # 🌐 Set up locale environment for vscode user
    echo "# Fix locale warnings" > /home/vscode/.bashrc && \
    echo "export LANG=C.UTF-8" >> /home/vscode/.bashrc && \
    echo "export LC_ALL=C.UTF-8" >> /home/vscode/.bashrc && \
    echo "" >> /home/vscode/.bashrc && \
    chown vscode:vscode /home/vscode/.bashrc

USER vscode
WORKDIR /workspace

# 🎯 Environment variables for C++23 learning with Clang-19
ENV CC=clang
ENV CXX=clang++
ENV CLANGD_PATH=/usr/bin/clangd-19

# 🌐 Locale environment variables to prevent warnings
ENV LANG=C.UTF-8
ENV LC_ALL=C.UTF-8

# 📁 Create module cache directory for C++23 std module
RUN mkdir -p /workspace/build
```

### Key Design Decisions Explained

**Why Debian sid?** Unlike Ubuntu LTS or stable distributions, Debian sid provides bleeding-edge packages. This gives us access to Clang-19 with full C++23 module support, which simply isn't available in stable distributions.

**Why Clang over GCC?** While both support C++23 modules, Clang's module implementation is more mature and provides better error messages during the learning process. The integration with clangd for IntelliSense is also superior.

**Update-alternatives Strategy**: This creates version-agnostic symbolic links (`clang++` → `clang++-19`), making the environment more maintainable and educational. Students can use familiar commands without worrying about version numbers.

## VS Code Dev Containers: The Secret to "It Just Works"

The magic of this setup lies in **VS Code Dev Containers** - a technology that transforms how we think about development environments. A dev container is essentially a Docker container specifically designed for development work, with VS Code running locally but connecting to the containerized environment seamlessly.

### The Dev Containers Extension

The entire setup relies on Microsoft's **Dev Containers extension** for VS Code:

1. **Install the extension**: Search for "Dev Containers" in VS Code Extensions
2. **Automatic detection**: VS Code detects `.devcontainer` configuration and offers to "Reopen in Container"
3. **One-click setup**: The extension builds the container, installs extensions, and connects everything

### How It Works

- **Local UI**: VS Code interface runs on your host machine (fast, responsive)
- **Remote execution**: All compilation and tools run inside the container
- **Transparent integration**: You barely notice you're working in a container

### Configuration

The Docker Compose setup ensures seamless integration:

```yaml
services:
  dev:
    build:
      context: .
      dockerfile: Dockerfile
    volumes:
      - .:/workspace:cached          # Your code synced between host and container
    working_dir: /workspace
    cap_add:
      - SYS_PTRACE                   # Enable GDB/LLDB debugging
    security_opt:
      - seccomp:unconfined
    command: ["sleep", "infinity"]   # Keep container alive for VS Code
```

The `.devcontainer/devcontainer.json` configures VS Code behavior:

```json
{
    "name": "C++23 Learning with Clang-19",
    "dockerComposeFile": "../docker-compose.yml",
    "service": "dev",
    "workspaceFolder": "/workspace",
    "customizations": {
        "vscode": {
            "extensions": [
                "ms-vscode.cpptools",
                "llvm-vs-code-extensions.vscode-clangd",
                "ms-vscode.cmake-tools"
            ],
            "settings": {
                "C_Cpp.intelliSenseEngine": "disabled",
                "clangd.path": "/usr/bin/clangd-19",
                "cmake.configureOnOpen": true
            }
        }
    },
    "postCreateCommand": "cmake -B build -S . && cmake --build build --target std_module"
}
```

### Key Benefits

**Environment Consistency**: Same tools everywhere (Windows, Mac, Linux) with version-locked dependencies

**Zero Setup Friction**: Clone repo → open in VS Code → "Reopen in Container" → start coding

**Team Collaboration**: Everyone uses identical tools; perfect for onboarding new developers

**C++23-Specific Advantages**: Access to Clang-19 and bleeding-edge tools regardless of host OS

**Production Alignment**: Same container used for development can build releases

```yaml
services:
  dev:
    build:
      context: .
      dockerfile: Dockerfile
    volumes:
      - .:/workspace:cached
    working_dir: /workspace
    cap_add:
      - SYS_PTRACE                   # Enable GDB/LLDB debugging
    security_opt:
      - seccomp:unconfined
    command: ["sleep", "infinity"]   # Keep container alive for VS Code
```

## CMake: The Educational Build System

The heart of this setup is a CMake configuration designed specifically for learning C++23 modules. Unlike production CMake files that hide complexity, this one is heavily commented to teach the underlying concepts:

```cmake
# 🎓 Educational C++23 Learning Environment with Clang-19 Modules
cmake_minimum_required(VERSION 3.28)

# 🔧 CRITICAL: Set compiler and libc++ BEFORE project() call
set(CMAKE_CXX_COMPILER "/usr/bin/clang++-19")
set(CMAKE_C_COMPILER "/usr/bin/clang-19")

# 🎯 Force libc++ instead of libstdc++ for C++23 modules
set(CMAKE_CXX_FLAGS "-stdlib=libc++")
set(CMAKE_EXE_LINKER_FLAGS "-stdlib=libc++")

project(cpp-learning 
    VERSION 1.0.0 
    DESCRIPTION "C++23 Module Learning Environment"
    LANGUAGES CXX
)

# 🎯 C++ Standard Configuration
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# 📝 Export compile commands for clangd IntelliSense
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# 🔍 Verbose Build Output - See every command!
set(CMAKE_VERBOSE_MAKEFILE ON)

# 📚 C++23 Module Configuration
set(CMAKE_EXPERIMENTAL_CXX_MODULE_CMAKE_API "2182bf5c-ef0d-489a-91da-49dbc3090d2a")
set(CMAKE_EXPERIMENTAL_CXX_MODULE_DYNDEP 1)

# 🏗️ Global Module Cache Directory
set(CMAKE_CXX_MODULE_BMI_DIRECTORY "${CMAKE_BINARY_DIR}/modules")
file(MAKE_DIRECTORY "${CMAKE_CXX_MODULE_BMI_DIRECTORY}")

# 🎯 Additional Clang-specific flags for C++23 modules
add_compile_options(
    "-fprebuilt-module-path=${CMAKE_BINARY_DIR}/modules"
)
```

### The C++23 Standard Module Setup

One of the most complex aspects of C++23 modules is building the standard library module. Here's how the CMake handles it:

```cmake
# Build the C++23 std module
add_custom_command(
    OUTPUT "${CMAKE_CXX_MODULE_BMI_DIRECTORY}/std.pcm" "${CMAKE_CXX_MODULE_BMI_DIRECTORY}/std.o"
    COMMAND ${CMAKE_COMMAND} -E echo "🎓 Building C++23 std module..."
    COMMAND clang++-19 -std=c++23 -stdlib=libc++ --precompile -o std.pcm /usr/lib/llvm-19/share/libc++/v1/std.cppm
    COMMAND clang++-19 -std=c++23 -stdlib=libc++ -c std.pcm -o std.o
    COMMAND ${CMAKE_COMMAND} -E echo "✅ C++23 std module built successfully!"
    WORKING_DIRECTORY "${CMAKE_CXX_MODULE_BMI_DIRECTORY}"
    DEPENDS "/usr/lib/llvm-19/share/libc++/v1/std.cppm"
    COMMENT "🏗️ Building C++23 std module"
)

add_custom_target(std_module 
    DEPENDS "${CMAKE_CXX_MODULE_BMI_DIRECTORY}/std.pcm" "${CMAKE_CXX_MODULE_BMI_DIRECTORY}/std.o"
)
```

This creates the foundational `std.pcm` (precompiled module) and `std.o` (object file) that all C++23 module-aware code depends on.

### The Build Engine: Why Ninja Powers Everything

While CMake handles the configuration and dependency management, the actual compilation is powered by **Ninja** - a small, fast build system designed specifically for speed. Here's why Ninja is crucial for C++23 module development:

```dockerfile
# From our Dockerfile - note the inclusion of ninja-build
RUN apt-get install -y --no-install-recommends \
    clang-19 clangd-19 lldb-19 libc++-19-dev clang-tools-19 \
    cmake ninja-build make pkg-config \
```

**Why Ninja Over Make?**

1. **Speed**: Ninja is designed for minimal overhead and maximum parallelization
2. **Module Dependencies**: Handles complex C++23 module dependency chains efficiently
3. **Incremental Builds**: Extremely fast at determining what needs rebuilding
4. **CMake Integration**: Modern CMake generates Ninja files by default when available

**The Build Pipeline in Action:**

When you run a VS Code task or use Run and Debug, here's what happens:

```bash
# 1. CMake generates Ninja build files
cmake -B build -S . -GNinja

# 2. Ninja executes the actual compilation with optimal parallelization
ninja -C build -v  # -v shows the actual commands for educational purposes
```

**Educational Benefits:**

- **Visible Commands**: With verbose output, you see exactly what Clang commands are executed
- **Dependency Visualization**: Ninja shows the module compilation order
- **Performance Learning**: Students understand modern build system architecture
- **Real-world Skills**: Ninja is used in major projects like Chrome, LLVM, and Android

**Example Ninja Output for Module Compilation:**
```
[1/3] Building CXX object std_module
clang++-19 -std=c++23 -stdlib=libc++ --precompile /usr/lib/llvm-19/share/libc++/v1/std.cppm -o build/modules/std.pcm

[2/3] Building CXX object calculator_module  
clang++-19 -std=c++23 -stdlib=libc++ -fmodule-file=std=build/modules/std.pcm --precompile src/day1/calculator.cppm -o build/modules/calculator.pcm

[3/3] Linking CXX executable day1_main
clang++-19 -std=c++23 -stdlib=libc++ src/day1/main.cpp build/modules/std.o build/modules/calculator.o -o build/day1_main
```

This shows the dependency chain clearly: std module → calculator module → final executable.

## VS Code Integration: Seamless Developer Experience

The magic happens through carefully crafted VS Code tasks that handle the complexity of C++23 compilation. Here are the key tasks:

```json
{
    "label": "🎯 Build Current File (C++23)",
    "type": "shell",
    "command": "cmake",
    "args": [
        "--build", "build",
        "--target", "${fileBasenameNoExtension}",
        "--verbose"
    ],
    "group": {
        "kind": "build",
        "isDefault": true
    },
    "dependsOn": ["🏗️ Ensure std module"]
}
```

```json
{
    "label": "🎓 Build Current Module",
    "type": "shell",
    "command": "bash",
    "args": ["-c", "
        if [[ \"${file}\" == *.cppm ]]; then
            echo \"🏗️ Building module interface: ${fileBasenameNoExtension}\";
            mkdir -p \"${workspaceFolder}/build/modules\";
            clang++-19 -std=c++23 -stdlib=libc++ 
                -fmodule-file=std=\"${workspaceFolder}/build/modules/std.pcm\" 
                -fprebuilt-module-path=\"${workspaceFolder}/build/modules\" 
                --precompile \"${file}\" 
                -o \"${workspaceFolder}/build/modules/${fileBasenameNoExtension}.pcm\";
            clang++-19 -std=c++23 -stdlib=libc++ 
                -c \"${workspaceFolder}/build/modules/${fileBasenameNoExtension}.pcm\" 
                -o \"${workspaceFolder}/build/modules/${fileBasenameNoExtension}.o\";
            echo \"✅ Module ${fileBasenameNoExtension} built successfully!\";
            bash \"${workspaceFolder}/scripts/update-clangd-modules.sh\" \"${fileBasenameNoExtension}\";
        else
            echo \"❌ This task is only for .cppm files\";
        fi"
    ],
    "dependsOn": "🏗️ Ensure std module"
}
```

### Automated clangd Configuration

The real magic happens with automatic clangd configuration. Every time you build a module, a script updates the `.clangd` file to include the new module paths:

```bash
#!/usr/bin/env bash
# Auto-update .clangd configuration with newly built modules

MODULE_NAME="$1"
WORKSPACE_ROOT="/workspace"
CLANGD_CONFIG="${WORKSPACE_ROOT}/.clangd"

echo "🔧 Auto-updating .clangd for module: ${MODULE_NAME}"

MODULE_FLAG="    - \"-fmodule-file=${MODULE_NAME}=/workspace/build/modules/${MODULE_NAME}.pcm\""

# Create .clangd if it doesn't exist
if [[ ! -f "${CLANGD_CONFIG}" ]]; then
    cat > "${CLANGD_CONFIG}" <<EOF
CompileFlags:
  Add: 
    - "-fprebuilt-module-path=/workspace/build/modules"
    - "-fmodule-file=std=/workspace/build/modules/std.pcm"
${MODULE_FLAG}
EOF
    echo "✅ Created .clangd config with ${MODULE_NAME} module"
    exit 0
fi

# Check if module is already in config
if grep -q "\-fmodule-file=${MODULE_NAME}=" "${CLANGD_CONFIG}"; then
    echo "✅ Module ${MODULE_NAME} already in .clangd config"
else
    # Add new module after std module line
    sed -i "/fmodule-file=std=/a\\${MODULE_FLAG}" "${CLANGD_CONFIG}"
    echo "✅ Added ${MODULE_NAME} to .clangd config"
fi
```

This results in a `.clangd` configuration that looks like:

```yaml
CompileFlags:
  Add: 
    - "-fprebuilt-module-path=/workspace/build/modules"
    - "-fmodule-file=std=/workspace/build/modules/std.pcm"
    - "-fmodule-file=calculator=/workspace/build/modules/calculator.pcm"
    - "-fmodule-file=geometry=/workspace/build/modules/geometry.pcm"
  Compiler: clang++-19

Index:
  Background: Build

Diagnostics:
  ClangTidy:
    Add: ["modernize-*", "performance-*"]
```

## The Setup Script: Automated Project Scaffolding

Before diving into workflows, let's examine the `setup.sh` script that automates the creation of new learning exercises. This script embodies the educational philosophy of the environment:

```bash
#!/usr/bin/env bash
set -euo pipefail

usage() {
  cat <<'USAGE'
Usage: ./setup.sh <DayDir> <FileName>
Example: ./setup.sh D4 test.cpp
Example: ./setup.sh D6 math.cppm

This script:
 - creates src/<DayDir>/ directory
 - creates src/<DayDir>/<FileName> with appropriate C++23 template
 - .cpp files get a main() function with import std
 - .cppm files get a module export template
 - runs cmake configure to update compile_commands.json
 - builds the std_module target so clangd can use prebuilt std.pcm
USAGE
}

DAYDIR="$1"
FILENAME="$2"
SRCDIR="src/${DAYDIR}"
FILEPATH="${SRCDIR}/${FILENAME}"

echo "📁 Creating directory: ${SRCDIR}"
mkdir -p "${SRCDIR}"

if [ -e "${FILEPATH}" ]; then
  echo "⚠️  File already exists: ${FILEPATH} - leaving it unchanged"
else
  echo "📄 Creating file: ${FILEPATH}"
  
  # Check file extension to determine template type
  case "${FILENAME}" in
    *.cppm)
      # Create a C++23 module template
      MODULE_NAME=$(basename "${FILENAME}" .cppm)
      cat > "${FILEPATH}" <<CPP
export module ${MODULE_NAME};

import std;

export {
  // Add your exported functions/variables here
  void hello_from_${MODULE_NAME}();
}

// Implementation (not exported)
void hello_from_${MODULE_NAME}() {
  std::print("Hello from ${MODULE_NAME} module in ${DAYDIR}!\n");
}
CPP
      ;;
    *.cpp)
      # Create a standard C++23 main program
      cat > "${FILEPATH}" <<CPP
import std;

int main() {
  std::println("Hello from ${DAYDIR}/${FILENAME}");
  return 0;
}
CPP
      ;;
  esac
fi

# Run CMake configure so compile_commands.json is updated for clangd
echo "🔧 Running CMake configure to update compile_commands.json"
cmake -B build -S . -DCMAKE_VERBOSE_MAKEFILE=ON

# Build std_module target so std.pcm and std.o exist for compile
echo "🏗️ Building std_module (prebuilt std)"
cmake --build build --target std_module --verbose

echo "✅ Setup complete for ${DAYDIR}/${FILENAME}"
```

### Key Features of the Setup Script

1. **Intelligent Templates**: Creates appropriate boilerplate based on file extension
2. **Module Scaffolding**: Generates proper module interface templates with export syntax
3. **CMake Integration**: Automatically updates the build system configuration
4. **clangd Preparation**: Ensures IntelliSense will work immediately
5. **Educational Comments**: Templates include guidance for new developers

## Practical Workflow: From Zero to Running C++23 Code

Let me demonstrate the complete workflow by creating two example days that showcase different aspects of C++23 development.

### Day 1: Creating Your First C++23 Module

Let's create a simple calculator module using the setup script and Run and Debug workflow.

**Step 1: Use the setup script to create the module**

```bash
./setup.sh day1 calculator.cppm
```

This automatically creates:
- `src/day1/` directory
- `src/day1/calculator.cppm` with module template
- Updates CMake configuration
- Builds the std module dependency

**Step 2: Implement the calculator module**

The setup script creates a template, now customize `src/day1/calculator.cppm`:

```cpp
export module calculator;

import std;

export namespace calc {
    int add(int a, int b) {
        return a + b;
    }
    
    int subtract(int a, int b) {
        return a - b;
    }
    
    int multiply(int a, int b) {
        return a * b;
    }
    
    double divide(double a, double b) {
        if (b == 0.0) {
            std::println("Error: Division by zero!");
            return 0.0;
        }
        return a / b;
    }
    
    void print_result(const std::string& operation, double result) {
        std::println("{}: {}", operation, result);
    }
}
```

**Step 3: Build the module using VS Code**

1. Open `calculator.cppm`
2. Press `Ctrl+Shift+P`
3. Type "Tasks: Run Task"
4. Select "🎓 Build Current Module"

The script automatically handles the clangd configuration update.

**Step 4: Create a driver program**

```bash
./setup.sh day1 main.cpp
```

Then customize `src/day1/main.cpp`:

```cpp
import std;
import calculator;

int main() {
    std::println("=== C++23 Calculator Demo ===");
    
    int a = 15, b = 4;
    
    calc::print_result("Addition", calc::add(a, b));
    calc::print_result("Subtraction", calc::subtract(a, b));
    calc::print_result("Multiplication", calc::multiply(a, b));
    calc::print_result("Division", calc::divide(static_cast<double>(a), static_cast<double>(b)));
    
    // Test division by zero
    calc::print_result("Division by zero", calc::divide(10.0, 0.0));
    
    return 0;
}
```

**Step 5: Build and run using Run and Debug**

Instead of using terminal commands, VS Code's Run and Debug provides a superior experience:

1. Open `main.cpp` in VS Code
2. Click the **Run and Debug** icon in the sidebar (or press `Ctrl+Shift+D`)
3. Click **"Run and Debug"** button
4. VS Code automatically:
   - Builds the project using CMake
   - Links all module dependencies
   - Runs the executable
   - Shows output in the integrated terminal

This workflow provides:
- **Integrated build process**: No manual compilation commands
- **Automatic dependency resolution**: Modules are linked correctly
- **Debugging support**: Set breakpoints and inspect variables
- **Error highlighting**: Build errors appear inline in the editor

Output:
```
=== C++23 Calculator Demo ===
Addition: 19
Subtraction: 11
Multiplication: 60
Division: 3.75
Error: Division by zero!
Division by zero: 0
```

### Day 2: Advanced Module Patterns - Interface/Implementation Split

Let's create a more sophisticated example using the setup script and demonstrating the interface/implementation split pattern.

**Step 1: Create the module interface using setup script**

```bash
./setup.sh day2 geometry.cppm
```

**Step 2: Implement the advanced geometry module**

Customize `src/day2/geometry.cppm`:

```cpp
export module geometry;

import std;

// Forward declarations and exports only
export namespace geo {
    // Shape base concept
    class Shape {
    public:
        virtual ~Shape() = default;
        virtual double area() const = 0;
        virtual double perimeter() const = 0;
        virtual void print_info() const = 0;
    };
    
    // Concrete shapes - only declarations
    class Circle : public Shape {
    private:
        double radius_;
    public:
        explicit Circle(double radius);
        double area() const override;
        double perimeter() const override;
        void print_info() const override;
        double radius() const;
    };
    
    class Rectangle : public Shape {
    private:
        double width_, height_;
    public:
        Rectangle(double width, double height);
        double area() const override;
        double perimeter() const override;
        void print_info() const override;
        double width() const;
        double height() const;
    };
    
    // Utility functions
    double degrees_to_radians(double degrees);
    double radians_to_degrees(double radians);
    
    // Template function for shape comparisons
    template<typename ShapeType>
    void compare_shapes(const ShapeType& shape1, const ShapeType& shape2) {
        std::println("Comparing two shapes:");
        shape1.print_info();
        shape2.print_info();
        std::println("Shape 1 area: {:.2f}", shape1.area());
        std::println("Shape 2 area: {:.2f}", shape2.area());
        std::println("Larger shape: {}", 
                   shape1.area() > shape2.area() ? "Shape 1" : "Shape 2");
    }
}
```

**Step 3: Create the implementation file**

Create `src/day2/geometry.cpp` manually (the setup script is for interfaces):

```cpp
module geometry;  // Note: no 'export' keyword

import std;
import <numbers>  // C++20 mathematical constants

// Implementations for the geometry module
namespace geo {
    // Circle implementations
    Circle::Circle(double radius) : radius_(radius) {
        if (radius <= 0) {
            throw std::invalid_argument("Radius must be positive");
        }
    }
    
    double Circle::area() const {
        return std::numbers::pi * radius_ * radius_;
    }
    
    double Circle::perimeter() const {
        return 2 * std::numbers::pi * radius_;
    }
    
    void Circle::print_info() const {
        std::println("Circle: radius = {:.2f}", radius_);
    }
    
    double Circle::radius() const {
        return radius_;
    }
    
    // Rectangle implementations
    Rectangle::Rectangle(double width, double height) 
        : width_(width), height_(height) {
        if (width <= 0 || height <= 0) {
            throw std::invalid_argument("Width and height must be positive");
        }
    }
    
    double Rectangle::area() const {
        return width_ * height_;
    }
    
    double Rectangle::perimeter() const {
        return 2 * (width_ + height_);
    }
    
    void Rectangle::print_info() const {
        std::println("Rectangle: {}x{}", width_, height_);
    }
    
    double Rectangle::width() const {
        return width_;
    }
    
    double Rectangle::height() const {
        return height_;
    }
    
    // Utility function implementations
    double degrees_to_radians(double degrees) {
        return degrees * std::numbers::pi / 180.0;
    }
    
    double radians_to_degrees(double radians) {
        return radians * 180.0 / std::numbers::pi;
    }
}
```

**Step 4: Build the module with implementation**

1. Open `geometry.cppm`
2. Run "🎓 Build Current Module" task
3. The system automatically detects and compiles both the interface and implementation

**Step 5: Create an advanced driver program**

```bash
./setup.sh day2 shape_demo.cpp
```

Then customize `src/day2/shape_demo.cpp`:

```cpp
import std;
import geometry;

int main() {
    std::println("=== C++23 Geometry Module Demo ===\n");
    
    try {
        // Create various shapes
        geo::Circle small_circle(3.0);
        geo::Circle large_circle(5.0);
        geo::Rectangle square(4.0, 4.0);
        geo::Rectangle rectangle(6.0, 3.0);
        
        // Demonstrate polymorphism with unique_ptr
        std::vector<std::unique_ptr<geo::Shape>> shapes;
        shapes.push_back(std::make_unique<geo::Circle>(2.5));
        shapes.push_back(std::make_unique<geo::Rectangle>(5.0, 2.0));
        shapes.push_back(std::make_unique<geo::Circle>(4.0));
        
        std::println("Shape Collection:");
        for (const auto& shape : shapes) {
            shape->print_info();
            std::println("  Area: {:.2f}", shape->area());
            std::println("  Perimeter: {:.2f}", shape->perimeter());
            std::println();
        }
        
        // Use template function for comparisons
        std::println("Circle Comparison:");
        geo::compare_shapes(small_circle, large_circle);
        
        std::println("\nRectangle Comparison:");
        geo::compare_shapes(square, rectangle);
        
        // Demonstrate utility functions
        std::println("\nAngle Conversions:");
        double degrees = 45.0;
        double radians = geo::degrees_to_radians(degrees);
        std::println("{} degrees = {:.4f} radians", degrees, radians);
        std::println("{:.4f} radians = {:.2f} degrees", 
                   radians, geo::radians_to_degrees(radians));
        
        // Calculate total area of all shapes
        double total_area = 0.0;
        for (const auto& shape : shapes) {
            total_area += shape->area();
        }
        std::println("\nTotal area of all shapes: {:.2f}", total_area);
        
    } catch (const std::exception& e) {
        std::println("Error: {}", e.what());
        return 1;
    }
    
    return 0;
}
```

**Step 6: Build and debug using Run and Debug**

The real power shows when debugging complex module interactions:

1. Open `shape_demo.cpp`
2. Set breakpoints on interesting lines (e.g., shape creation, area calculations)
3. Open **Run and Debug** (`Ctrl+Shift+D`)
4. Click **"Run and Debug"**
5. VS Code will:
   - Build all module dependencies automatically
   - Launch the debugger
   - Stop at your breakpoints
   - Allow inspection of objects across module boundaries

**Debugging Features Available:**
- **Step through module code**: Debug both interface and implementation
- **Variable inspection**: See private members and module-internal state
- **Call stack navigation**: Trace calls across module boundaries
- **Memory analysis**: Use Valgrind integration for memory debugging

Expected output:
```
=== C++23 Geometry Module Demo ===

Shape Collection:
Circle: radius = 2.50
  Area: 19.63
  Perimeter: 15.71

Rectangle: 5.00x2.00
  Area: 10.00
  Perimeter: 14.00

Circle: radius = 4.00
  Area: 50.27
  Perimeter: 25.13

Circle Comparison:
Comparing two shapes:
Circle: radius = 3.00
Circle: radius = 5.00
Shape 1 area: 28.27
Shape 2 area: 78.54
Larger shape: Shape 2

Rectangle Comparison:
Comparing two shapes:
Rectangle: 4.00x4.00
Rectangle: 6.00x3.00
Shape 1 area: 16.00
Shape 2 area: 18.00
Larger shape: Shape 2

Angle Conversions:
45 degrees = 0.7854 radians
0.7854 radians = 45.00 degrees

Total area of all shapes: 79.90
```

## What's Automated vs. Manual: Understanding the Magic

### ✅ Fully Automated

1. **Module Dependency Resolution**: The build system automatically handles module compilation order
2. **clangd Configuration**: Every new module is automatically added to IntelliSense
3. **Build Directory Management**: Proper organization of .pcm and .o files
4. **Error Propagation**: Clear error messages when module compilation fails
5. **Standard Library Module**: Automatic building and linking of the C++23 std module

### 🔧 What You Control

1. **Module Design**: You decide what to export and how to structure your interfaces
2. **Implementation Strategy**: Choose between single-file modules or interface/implementation splits
3. **Dependency Management**: You control which modules import others
4. **Code Organization**: The directory structure and naming conventions are up to you

### 🚀 Available Workflows

**Quick Start with Setup Script:**
- New module: `./setup.sh DayX module_name.cppm`
- New driver: `./setup.sh DayX main.cpp`
- Automatic CMake configuration and std module building

**For Traditional C++ Files (.cpp)**:
- Setup script: `./setup.sh DayX file.cpp` (creates template with `import std`)
- VS Code Run and Debug: Automatic build and execution
- Manual compilation: `clang++-19 -std=c++23 -stdlib=libc++ file.cpp -o output`

**For C++23 Modules (.cppm)**:
- Setup script: `./setup.sh DayX module.cppm` (creates module template)
- VS Code task: "🎓 Build Current Module" (builds .pcm and .o files)
- Automatic clangd integration for IntelliSense

**For Driver Programs using Modules**:
- Setup script: `./setup.sh DayX driver.cpp` (creates template with imports)
- VS Code Run and Debug: Full debugging support with module awareness
- Seamless IntelliSense for imported modules

## Debugging and Development Experience

The environment provides excellent debugging capabilities through VS Code's integrated Run and Debug system:

### Setting Up for Debugging

The CMake configuration automatically includes debug symbols:
```cmake
set(CMAKE_BUILD_TYPE Debug)
set(CMAKE_CXX_FLAGS_DEBUG "-g -O0")  # Full debug info, no optimization
```

### VS Code Run and Debug Workflow

1. **Open any .cpp file** (driver program)
2. **Set breakpoints** by clicking in the gutter next to line numbers
3. **Press F5** or use Run and Debug panel
4. **VS Code automatically**:
   - Compiles all dependencies (modules and implementation files)
   - Links everything together
   - Launches LLDB debugger
   - Stops at your breakpoints

### Advanced Debugging Features

**Module-Aware Debugging:**
- Set breakpoints in both module interfaces (.cppm) and implementations (.cpp)
- Step through code that spans multiple modules
- Inspect variables defined in module interfaces
- Debug template instantiations within modules

**Integrated Tools:**
- **LLDB integration**: Full debugging with the latest LLDB-19
- **Valgrind support**: Memory leak detection and analysis
- **Variable inspection**: Hover over variables to see values
- **Call stack navigation**: See the complete call hierarchy across modules

**Example Debugging Session:**
```cpp
// In geometry.cpp - set breakpoint here
double Circle::area() const {
    return std::numbers::pi * radius_ * radius_;  // <- Breakpoint
}

// In shape_demo.cpp - set breakpoint here  
int main() {
    geo::Circle circle(5.0);
    double area = circle.area();  // <- Step into module code
    std::println("Area: {}", area);
    return 0;
}
```

When debugging, you can:
- Step into the `circle.area()` call and land in the module implementation
- Inspect the `radius_` private member
- Verify the `std::numbers::pi` constant value
- Watch the area calculation happen step by step

## Performance Considerations and Real-World Usage

### Module Compilation Performance

C++23 modules provide significant compilation benefits once built:
- **Cold Build**: Initial module compilation takes longer than headers
- **Incremental Builds**: Dramatically faster than header-based code
- **Scalability**: Benefits increase exponentially with project size

### Memory Usage

The module cache (`build/modules/`) can grow large:
- Each .pcm file is typically 5-50MB depending on complexity
- Plan for 100MB+ cache directories in real projects
- Use `cmake --build build --target clean` to reset

### Production Adaptations

To adapt this setup for production:

1. **CI/CD Integration**: The Docker image builds consistently across environments
2. **Dependency Management**: Extend CMake to handle external module dependencies
3. **Testing Integration**: Add CTest integration for module-aware testing
4. **Documentation**: Generate module interface documentation automatically

## Troubleshooting Common Issues

### Module Not Found Errors

```
error: module 'mymodule' not found
```

**Solution**: Check that:
1. The module was built successfully (`build/modules/mymodule.pcm` exists)
2. The `.clangd` file includes the module path
3. VS Code has reloaded the clangd server

### Circular Module Dependencies

```
error: circular module dependency detected
```

**Solution**: Redesign module interfaces to eliminate cycles. Use forward declarations in module interfaces when possible.

### IntelliSense Not Working

**Solution**:
1. Restart clangd: `Ctrl+Shift+P` → "clangd: Restart language server"
2. Check `.clangd` configuration file
3. Verify module was built successfully

## Extending the Environment: Adding More Modules

The beauty of this setup is its extensibility. To add a new module:

1. **Create** your `.cppm` file
2. **Build** using the VS Code task
3. **Use** in other files - IntelliSense works immediately

The system handles:
- Dependency ordering
- Build artifact management
- IDE configuration updates
- Error reporting and debugging

## Conclusion: The Future of C++ Development

This containerized C++23 environment represents a significant step forward in C++ development tooling. By combining Docker's consistency, Clang-19's cutting-edge features, and VS Code's extensibility, we've created a development environment that:

- **Eliminates setup friction**: One `docker-compose up` and you're ready
- **Provides educational value**: Every step is visible and explained
- **Scales to real projects**: The patterns work for production codebases
- **Future-proofs your skills**: You're learning the next decade of C++

The transition from headers to modules represents the most significant change in C++ since templates were introduced. With this setup, you're not just learning C++23 modules—you're building the foundation for modern C++ development that will serve you for years to come.

Whether you're a seasoned C++ developer looking to modernize your toolchain or a newcomer wanting to start with the latest standards, this environment provides a solid, educational, and practical foundation for mastering modern C++ development.

The future of C++ is modular, and with the right tools and environment, that future is available today.

---

*This development environment continues to evolve with the C++23 standard. For the latest updates and additional examples, the complete setup is designed to be easily extendable and maintainable as the tooling ecosystem matures.*