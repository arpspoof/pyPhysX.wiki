### VSCode Setup
#### Plugins required
* C/C++
* CMake (Optional, to highlight cmake files)
* CMake Tools
* CMake Tools Helper
#### Configuration
##### Open File-/Preferences-/Settings-/Extensions
* Change Cmake Generator to Unix Makefiles
* Go to Cmake: Environment, open settings.json
* Add an item called "cmake.configureArgs", add put the following arguments into the array
  * "-DPHYSX_INSTALL_DIR='~/PhysX/physx/install/linux'"
  * "-DPHYSX_BUILD_DIR='~/PhysX/physx/bin/linux.clang/release'"
  * "-DEIGEN_DIR='~/eigen'"
* Reload the folder