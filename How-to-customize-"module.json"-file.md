# What is "module.json"
"module.json" is a file which helps to manage the version and platform for edge module. This file is used as the source information when building an edge module. In this file, it describes
* The repository of the module
* The version of the module
* The docker file used for each different platform
* The build arguments when running "docker build"
* The context path when running "docker build". By default it is the current folder of the "module.json" file. If your docker build needs files outside the current folder, please config the "contextPath" to the path which is the top of all necessary files. And make sure your the content
* The language of the module

The final tag of the image is combined with both version and platform as **\<repository\>:\<version\>-\<platform key\>**

Following is a sample "module.json" file. And the image tag for "amd64.debug" is **"localhost:5000/csharpmod:0.0.1-amd64.debug"**
```json 
{
    "$schema-version": "0.0.1",
    "description": "",
    "image": {
        "repository": "localhost:5000/csharpmod",
        "tag": {
            "version": "0.0.1",
            "platforms": {
                "amd64": "./Dockerfile.amd64", 
                "amd64.debug": "./Dockerfile.amd64.debug",
                "arm32v7": "./Dockerfile.arm32v7",
                "arm32v7.debug": "./Dockerfile.arm32v7.debug",
                "windows-amd64": "./Dockerfile.windows-amd64"
            }
        },
        "buildOptions": [],
        "contextPath": "./"
    },
    "language": "csharp"
}
```

***Note**: you could add your platform names as key under the "platforms" and also put the corresponding docker file path as the value.*