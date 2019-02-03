# Scaffold and Edit
### Azure IoT Edge: New IoT Edge Solution
Create a new Azure IoT Edge Solution. The created solution contains
* Deployment template file: deployment.template.json
    - It uses parameter ${MODULES.\<module\>} to reference the image name of modules under **modules** folder. The value will be expanded when building/generating manifest for the solution. 
* Deployment template file with debug flavor: deployment.debug.template.json
    - It uses parameter ${MODULES.\<module\>.debug} to reference the image name of the modules under **modules** folder. The value will be expanded when building/generating manifest for the solution.
* Modules folder: modules
  -  It contains the module projects created based the language user specified. For each module project, besides the source code, there are several docker files created targeting for different platforms and a module.json file is created to manage the module version and the module build information.
  
### Azure IoT Edge: Add IoT Edge Module
Add a module into the selected Azure IoT Edge Solution. 
* If the custom module type is selected (C, C#, Java, Node.js, Python, Azure Functions - C#). A module project is created under the **modules** folder. And the module is referenced in the **deployment.template.json** and **deployment.debug.template.json**.
* Otherwise, just the module referenced will be added into **deployment.template.json** and **deployment.debug.template.json**

### Azure IoT Edge: Build IoT Edge Module Image

### Azure IoT Edge: Build and Push IoT Edge Module Image
### Azure IoT Edge: Build IoT Edge Solution
### Azure IoT Edge: Build and Push IoT Edge Solution
### Azure IoT Edge: Generate IoT Edge Deployment Manifest
### Azure IoT Edge: Set Default Target Platform for Edge Solution

# Run Edge Solution in Simulator
### Azure IoT Edge: Setup IoT Edge Simulator
### Azure IoT Edge: Build and Run IoT Edge Solution in Simulator
### Azure IoT Edge: Run IoT Edge Solution in Simulator
### Azure IoT Edge: Start IoT Edge Hub Simulator for Single Module
### Azure IoT Edge: Set Module Credentials to User Settings
### Azure IoT Edge: Stop IoT Edge Simulator
### Azure IoT Edge: Edit module twin

# Deploy
### Azure IoT Edge: Create deployment for Edge device
