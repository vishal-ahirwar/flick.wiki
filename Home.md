
---

# 📘 Solix Wiki

## Overview

**Solix** is a command-line toolchain tailored for C and C++ developers. It simplifies the development workflow by automating tasks such as project scaffolding, dependency installation via [[vcpkg](https://github.com/microsoft/vcpkg)](https://github.com/microsoft/vcpkg), and build management using CMake.

### Key Features

* **Automated Project Setup**: Quickly scaffold new C/C++ projects with standardized directory structures and CMake configurations.
* **Dependency Management**: Seamlessly integrate external libraries using vcpkg without manual CMake adjustments.
* **Cross-Platform Compatibility**: Develop consistently across Windows, Linux, and macOS.
* **Integrated Unit Testing**: Easily set up and run tests using popular frameworks.
* **Version Control Integration**: Initialize Git repositories and manage version control effortlessly.
* **Continuous Integration Support**: Facilitate CI/CD workflows with built-in support.

---

## 🔧 Installation

### Prerequisites

* **CMake**: Ensure CMake is installed and added to your system's PATH.
* **vcpkg**: Install vcpkg for dependency management.
* **Git**: Required for version control features.

### Steps

1. **Clone the Repository**:

   ```bash
   git clone https://github.com/vishal-ahirwar/Solix.git
   ```



2. **Navigate to the Directory**:

   ```bash
   cd Solix
   ```



3. **Build Solix**:

   ```bash
   cmake -B build
   cmake --build build
   ```



4. **Add to PATH**:

   Add the `build` directory to your system's PATH to use Solix globally.

---

## 🚀 Getting Started

### Creating a New Project

```bash
solix create myapp
```



This command initializes a new C/C++ project named `myapp` with a standard directory structure and necessary configuration files.

### Installing Dependencies

```bash
solix install sdl2
solix install libpqxx
```



These commands utilize vcpkg to install `sdl2` and `libpqxx`, updating the project's configuration accordingly.

### Building the Project

```bash
solix build
```



Compiles the project using CMake and the installed dependencies.

### Building a Standalone Executable

```bash
solix build --standalone
```



Generates a standalone executable, bundling all necessary dependencies.([[Stack Overflow](https://stackoverflow.com/questions/60546658/what-are-the-differences-between-c-toolchains-and-compilers?utm_source=chatgpt.com)][1])

---

## 📂 Project Structure

A typical Solix project includes:([[ntraft.com](https://ntraft.com/a-taxonomy-of-toolchains/?utm_source=chatgpt.com)][2])

```
myapp/
├── CMakeLists.txt
├── include/
│   └── myapp/
├── src/
│   └── main.cpp
├── tests/
│   └── test_main.cpp
├── vcpkg.json
└── README.md
```



* **CMakeLists.txt**: Build configuration file.
* **include/**: Header files.
* **src/**: Source files.
* **tests/**: Unit tests.
* **vcpkg.json**: Dependency definitions.
* **README.md**: Project documentation.([[Ubuntu Wiki](https://wiki.ubuntu.com/ToolChain?utm_source=chatgpt.com)][3])

---

## 🧪 Testing

Solix supports integration with popular testing frameworks like [[Catch2](https://github.com/catchorg/Catch2)](https://github.com/catchorg/Catch2) and [[Google Test](https://github.com/google/googletest)](https://github.com/google/googletest).

### Running Tests

```bash
solix test
```



Executes all tests located in the `tests/` directory.

---

---

## 📚 Documentation

For more detailed information, visit the [[Solix GitHub Repository](https://github.com/vishal-ahirwar/Solix)](https://github.com/vishal-ahirwar/Solix).

---
