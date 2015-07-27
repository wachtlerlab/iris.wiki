To setup Iris and get it running, please follow these steps:

Clone the Repo<br>
Install following dependenceis<br>

* `sudo apt-get install cmake`
* `sudo apt-get install libboost-all-dev`
* `sudo apt-get install opengl`
* `sudo apt-get install freeglut3-dev `
* `sudo apt-get install clang`
* `sudo apt-get install clang-3.5`
* `sudo apt-get install libglfw3-dev libglm`
* `sudo apt-get install libglfw3-dev `
* `sudo apt-get install libXrandr-dev`
* `sudo apt-get install libglm-dev`
* `sudo apt-get install libhdf5-dev`
* `sudo apt-get install libglew-dev`
* `sudo apt-get install freetype2-dev`
* `sudo apt-get install libfreetype2-dev`
* `sudo apt-get install libfreetype6-dev`
* `sudo apt-get install libcminpack-dev`
* `sudo apt-get install libyaml-cpp-dev`
* `sudo apt-get install libxi-dev`
* `sudo apt-get install liblapacke-dev`
* `sudo apt-get install libblas-dev`

Create a directory `build` in `/iris`<br>
Change working directory to this newly created `build` directory   (`cd build`)<br>
Execute following command: `CXX=clang-3.5 cmake ..`<br>