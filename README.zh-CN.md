<div align="center">

[![CN 中文](https://img.shields.io/badge/CN-中文-red)](README.zh-CN.md)
[![US English](https://img.shields.io/badge/US-English-blue)](README.md)

# ConZWNet-V2 Research 🔬

<img src="https://www.nufe.edu.cn/__local/4/44/4A/77CCDEE8C46A8DF241074190571_84A594DF_138DC.jpg" width="300">

**基于统一对比学习框架的鲁棒图像零水印验证工具**

</div>

> ❗ **重要声明**  
> 本工具是论文 *"ConZWNet-V2: A Unified Contrastive Learning Framework for Robust Image Zero-Watermarking"* 的官方实现。  
> 完整源代码将在论文正式接收后公开发布，敬请期待！

## 使用说明

1. **下载工具**  
   点击下方链接下载最新的 `zip` 压缩包：  
   [ConZWNet-V2-Demo.zip](https://github.com/kongweilong963/ConZWNet-V2-Demo/releases/download/v1.0/ConZWNet-V2-Demo.zip)

2. **文件说明**  
   - `ConZWNet-V2.exe`：主程序，双击即可运行。  
   - `weights.pth`：预训练模型权重（需与 exe 放在同一目录下）。  
   - `test_images/`：测试图片文件夹，包含可直接使用的样例图片。  
   - `README.md`：英文使用说明。

3. **使用步骤**  
   - **第一步**：解压下载的 `zip` 文件。  
   - **第二步**：确保 `weights.pth` 与 `ConZWNet-V2.exe` 在同一目录下。  
   - **第三步**：双击打开 `ConZWNet-V2.exe`。  
   - **第四步**：选择测试功能页：

     | 功能页 | 输入 | 输出 |
     |--------|------|------|
     | **鲁棒性测试** | 宿主图像 + 版权图像 + 攻击类型 | `Pred Copyright Label` + `BCR` |
     | **宿主可区分性** | 宿主图像1 + 宿主图像2 + 版权图像 | `NC` |
     | **版权可区分性** | 宿主图像 + 版权图像1 + 版权图像2 | `NC` |

   - **第五步**：上传对应图片（`test_images/` 文件夹中提供了测试样例）。  
   - **第六步**：点击 `Run Test` 运行测试。  
   - **第七步**：查看结果：  
     - `Pred Copyright Label`：上传的版权图像标签。  
     - `BCR`（比特正确率）：>= 0.90 表示零水印在攻击下保持鲁棒。  
     - `NC`（归一化相关系数）：< 0.50 表示具有有效的可区分性。

<img width="1217" height="938" alt="1" src="https://github.com/user-attachments/assets/7fac4a86-0a02-4694-98a6-5ed4eaf3a387" />
<img width="1217" height="938" alt="image" src="https://github.com/user-attachments/assets/0fa037f4-77f2-4ce7-9e59-f50dfdc4906b" />
<img width="1217" height="938" alt="image" src="https://github.com/user-attachments/assets/239fc902-7ed6-4e6b-b59d-878c6fc19065" />


## 系统要求

- Windows 10 / 11  
- 无需 GPU（支持 CPU 推理）  
- 无需安装 Python 环境
