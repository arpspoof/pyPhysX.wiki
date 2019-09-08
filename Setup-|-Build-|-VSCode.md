### Build and Install PhysX
* Clone the latest PhysX git repository
* Run PhysX/physx/generate_projects.sh
* Go to PhysX/physx/compiler/linux-release 
* Run make, then make install

Note: Installation files will be in PhysX/physx/install/linux; Build files will be in PhysX/physx/bin/linux.clang/release

### Build
* Create a folder named build and cd to this folder
* Run cmake to the parent folder and specify the following arguments:
  * PHYSX_INSTALL_DIR (PhysX installation files folder)
  * PHYSX_BUILD_DIR (PhysX build files folder)
  * EIGEN_DIR (eigen's folder)
* Run make

CMake Example:
`cmake -DPHYSX_INSTALL_DIR='~/PhysX/physx/install/linux' -DPHYSX_BUILD_DIR='~/PhysX/physx/bin/linux.clang/release' -DEIGEN_DIR='~/eigen' ..`  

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