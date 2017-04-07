# Building the Examples

1. Install cmake (v3.7 or higher required).
2. Install Protobuf (v2.6.1 or higher required).
3. Now you are ready to build the OSMP examples:
    * Clone [OSMP from GitHub](https://github.com/OpenSimulationInterface/osi-sensor-model-packaging.git) and navigate to this directory using a terminal
    * Initialize and Update the referenced OSI sub-module: `git submodule update --init`
    * Create a new directory `build` and navigate into it using the following command: `mkdir examples/build && cd examples/build` 
    * Generate a build configuration:
      ```cmd 
      cmake .. [-G <generator>] 
      ```
      Now you can build the examples using the following command:
      ```cmd 
      cmake --build . 
      ```
