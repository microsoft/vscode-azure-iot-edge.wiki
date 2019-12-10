"deployment.\*.template.json" is compatible with the [edge deployment manifest](https://docs.microsoft.com/en-us/azure/iot-edge/module-composition) JSON document. And after running command **"Azure IoT Edge: Build/Build and Push Edge Solution"** or **"Azure IoT Edge: Generate IoT Edge Deployment manifest"**. The final edge deployment manifest "deployment.\*.json" will be generated under "config" folder.

"deployment.\*.template.json" helps to improve manifest editing experience. And also provide the capability to parse environment variables, module reference schema. Following list the differences between "deployment.\*.template.json" and edge deployment manifest.
* "createOptions" supports JSON object in  "deployment.\*.template.json" while the value should be string in edge deployment manifest.
* Environment variables could be used for example "$VALUE", and it will be expanded in the generated edge deployment manifest.
* Module reference schema
  1. Reference the module under the "modules" folder. For example the "csharpmodule" under "modules" folder

     **${MODULES.csharpmodule}**

     **${MODULES.csharpmodule.debug}**

     **${MODULES.csharpmodule.[platform key]}** for example ${MODULES.csharpmodule.amd64.debug}

  2. Reference the module outside the current solution, or other path. For example a module at relative path "../../outmodule"

     **${MODULEDIR.<../../outmodule>}**

     **${MODULEDIR.<../../outmodule>.debug}**

     **${MODULEDIR.<../../outmodule>.[platform key]}** for example ${MODULEDIR.<../../outmodule>.amd64.debug}
  
  When building the module images in the deployment, it will first get the "module.json" file under the module folder, and with the global  
 