<div align="center">

[![CN 中文](https://img.shields.io/badge/CN-中文-red)](README.zh-CN.md)
[![US English](https://img.shields.io/badge/US-English-blue)](README.md)

# ConZWNet-V2 Research 🔬

<img src="https://www.nufe.edu.cn/__local/4/44/4A/77CCDEE8C46A8DF241074190571_84A594DF_138DC.jpg" width="300">

**A Unified Contrastive Learning Framework for Robust Image Zero-Watermarking**

</div>

> ❗ **Important Notice**  
> This tool is the official implementation of the paper *"ConZWNet-V2: A Unified Contrastive Learning Framework for Robust Image Zero-Watermarking"*.  
> The source code will be fully released upon the paper's official acceptance. Stay tuned!

## How to Use

1. **Download the Tool**  
   Click the link below to download the latest `zip` file:  
   [ConZWNet-V2-Demo.zip](https://github.com/kongweilong963/ConZWNet-V2-Demo/releases/download/v1.0/ConZWNet-V2-Demo.zip)

2. **File Description**  
   - `ConZWNet-V2.exe`: The main executable file for running the tool.  
   - `weights.pth`: Pre-trained model weights (must be placed in the same directory as the exe).  
   - `test_images/`: A folder containing test images required for running the tool.  
   - `README.md`: The user guide document.

3. **Usage Steps**  
   - **Step 1**: Extract the downloaded `zip` file.  
   - **Step 2**: Ensure `weights.pth` is in the same directory as `ConZWNet-V2.exe`.  
   - **Step 3**: Double-click to open `ConZWNet-V2.exe`.  
   - **Step 4**: Select one of the three test tabs:

     | Tab | Inputs | Output |
     |-----|--------|--------|
     | **Robustness Test** | Host Image + Copyright Image + Attack Type | `Pred Copyright Label` + `BCR` |
     | **Host Distinguishability** | Host Image 1 + Host Image 2 + Copyright Image | `NC` |
     | **Copyright Distinguishability** | Host Image + Copyright Image 1 + Copyright Image 2 | `NC` |

   - **Step 5**: Upload the corresponding images (a set of test cases is provided in the `test_images/` folder).  
   - **Step 6**: Click `Run Test` to evaluate the network's performance.  
   - **Step 7**: View the results:  
     - `Pred Copyright Label`: The label of the uploaded copyright image.  
     - `BCR` (Bit Correct Rate): Values >= 0.90 indicate robust watermark preservation under attack.  
     - `NC` (Normalized Correlation): Values < 0.50 indicate effective distinguishability.

<img width="1217" height="938" alt="1" src="https://github.com/user-attachments/assets/7fac4a86-0a02-4694-98a6-5ed4eaf3a387" />
<img width="1217" height="938" alt="image" src="https://github.com/user-attachments/assets/0fa037f4-77f2-4ce7-9e59-f50dfdc4906b" />
<img width="1217" height="938" alt="image" src="https://github.com/user-attachments/assets/239fc902-7ed6-4e6b-b59d-878c6fc19065" />

## System Requirements

- Windows 10 / 11  
- No GPU required (CPU inference supported)  
- No Python installation required
