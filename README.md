# !IMPORTANT!
**RUHMI v3.0 is now available. Please use v3.0 or later for all new and ongoing development**

**RUHMI v3.0 is the latest generation of Renesas' foundational AI software, with an updated compiler and runtime and a consistent AI development experience across Renesas MCUs and MPUs.**

**[RUHMI MPU DRP-AI3 V3.x](https://github.com/renesas/ruhmi-mpu-drp-ai3)**   
**New users: start your project with v3.0 or later.**
**Existing v2.x users: start migrating to v3.0 or later.**

**For any assistance, contact your local Renesas representative or contact [Renesas Technical Support](https://www.renesas.com/support).**

----

# RUHMI (Robust Unified Heterogeneous Model Integration) for RZ/V series is a framework for AI model optimization and deployment, powered by EdgeCortix&reg; MERA.

Renesas [RUHMI](https://www.renesas.com/en/software-tool/ruhmi-framework)[^1] is the name of the AI framework provided by Renesas. RUHMI aims to provide a common AI tool 
environment across MCU and MPU devices.

----

 - [DRP-AI TVM](https://www.renesas.com/application/key-technology/artificial-intelligence/ai-accelerator-drp-ai/ai-tool-drp-ai-tvm)[^2] has been integrated into the RUHMI Framework.
 - For the integration, EdgeCortix MERA&trade; compiler has been upgraded to version 2.0, which is same as the MCU environment.
 - For more information about MERA&trade;, please refer [About MERA&trade;](docs/About_mera.md).

## License

(C) Copyright EdgeCortix, Inc. 2022
(C) Copyright Renesas Electronics Corporation 2022
Contributors Licensed under an Apache-2.0 license.

## Supported Embedded Platforms

- Renesas RZ/V2L Evaluation Board Kit ([How to get](https://www.renesas.com/document/gde/rzv2l-contents-guide))
- Renesas RZ/V2M Evaluation Board Kit ([How to get](https://www.renesas.com/document/gde/rzv2m-contents-guide))
- Renesas RZ/V2MA Evaluation Board Kit ([How to get](https://www.renesas.com/document/gde/rzv2ma-contents-guide))
- Renesas RZ/V2H Evaluation Board Kit ([How to get](https://www.renesas.com/document/gde/rzv2h-group-handbook))
- Renesas RZ/V2N Evaluation Board Kit ([How to get](https://www.renesas.com/document/gde/rzv2n-group-handbook))

## Introduction

### Overview

This compiler stack is an extension of the DRP-AI Translator to the TVM backend. CPU and DRP-AI can work together for the inference processing of the AI models.
For more information on the features of DRP-AI TVM and various content (documents, demo videos, training videos, GUI demos, etc.), please refer to the [DRP-AI TVM on RZ/V Series (GitHub.IO) page](https://renesas-rz.github.io/rzv_drp-ai_tvm/).

<img src=./img/tool_stack.png width=350>

### File Configuration

| Directory | Details |
|:---|:---|
|tutorials |Sample compile script|
|apps |Sample inference application on the target board|
|setup | Setup scripts for building a TVM environment |
|obj |Pre-build runtime binaries|
|docs |"Model List", "Error List", documentation of TVM API wrapper for sample codes, and etc.|
|img |Image files used in this document|
|tvm | TVM repository from GitHub |
|3rdparty | 3rd party tools |
|how-to |Sample to solve specific problems, i.e., How to run validation between x86 and DRP-AI|
|pruning | Sample scripts to prune the models with DRP-AI Extension Package  |

## Installation

- [Installing DRP-AI TVM ](./setup/)

## Deploy AI models on DRP-AI

### Video

Following video shows brief tutorial for how to deploy ONNX model on RZ/V series board.  
[RZ/V DRP-AI TVM Tutorial - How to Run ONNX Model (YouTube)](https://www.youtube.com/watch?v=IqeZnVBEUxY)

<a href="https://www.youtube.com/watch?v=IqeZnVBEUxY"><img src="./img/thumbnail.png" width=500 alt="Tutorial Video"></a>  

### Overview

To deploy the AI model to DRP-AI on the target board, you need to compile the model with DRP-AI TVM[^1] to generate Runtime Model Data (Compile).  
SDK generated from RZ/V Linux Package and DRP-AI Support Package is required to compile the model.  

After compiled the model, you need to copy the file to the target board (Deploy).  
You also need to copy the C++ inference application and DRP-AI TVM[^1] Runtime Library to run the AI model inference.  

| RZ/V2L, RZ/V2M, RZ/V2MA |
|:---|
|<img src=./img/deploy_flow.png width=500>|

| RZ/V2H |
|:---|
|<img src=./img/deploy_flow_V2H.png width=500>|

Following pages show the example to compile the ResNet18 model and run it on the target board.  

### Compile model with DRP-AI TVM[^1]  

- [Compiling model for DRP-AI TVM (RZ/V2L, RZ/V2M and RZ/V2MA)](./tutorials)
- [Compiling model for DRP-AI TVM (RZ/V2H and RZ/V2N)](./tutorials/tutorial_RZV2H.md)

### Run inference on board  

- [Application Example for DRP-AI TVM (RZ/V2L, RZ/V2M and RZ/V2MA)](./apps)
- [Application Example for DRP-AI TVM (RZ/V2H and RZ/V2N)](./apps/build_appV2H.md)

#### [Option] Prune the model with DRP-AI Extension Package

- [What is Pruning and Quantization?](./pruning/README.md)
- [Installing DRP-AI Extention Package](./pruning/setup/README.md)
- [Pruning and retraining by DRP-AI Extension Package](./pruning/how-to/torchvision_resnet50/README.md)

## Sample Application  
To find more AI examples, please see [How-to](./how-to) page.  

<a href="./how-to"><img src="./img/sample_app_page.png" width=500 border="1"></a>  

## Confirmed AI Model
If you want to know which models have been tested by Renesas, please refer to [Model List](./docs/Model_List.md).

## Support  
### Error List  
If error occurred at compile/runtime operation, please refer [error list](./docs/Error_List.md).  

### Tips  
[How-to](./how-to) page includes following explanation.  
- profiler;  
- validation between x86 and DRP-AI;  
- etc.  

### Enquiries  
If you have any questions, please contact [Renesas Technical Support](https://www.renesas.com/support).  

[^1]: RUHMI Framework is powered by EdgeCortix MERA&trade;.   
[^2]: DRP-AI TVM is powered by EdgeCortix MERA&trade; Compiler Framework.   

