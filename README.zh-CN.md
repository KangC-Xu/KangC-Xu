# KangC Xu

[English](README.md) · 简体中文

**算法工程师 · 机器视觉、三维测量与应用人工智能**<br>
中国 · 苏州

我的工作是把相机图像和三维扫描数据变成可以核对的测量结果。从图像中找出定位标记，到完成传感器标定，再到让操作员看懂一个工件为什么合格，每一步都需要算法和软件配合。

**[OnePiece 视觉算法工作台](https://github.com/KangC-Xu/OnePiece/blob/main/README.zh-CN.md)** · [下载 Windows 版](https://github.com/KangC-Xu/OnePiece/releases/tag/v0.2.0) · [运行 Python 实验](https://github.com/KangC-Xu/OnePiece/blob/main/experiments/README.zh-CN.md)

[![扫描表面，避开边缘，比较上下两个台面的高度](https://cdn.jsdelivr.net/gh/KangC-Xu/KangC-Xu@86231f3/assets/industrial-measurement.zh-CN.svg)](assets/industrial-measurement.zh-CN.svg)

## 三个可以动手验证的实验

**[把阈值调高，哪个图形先消失？](https://github.com/KangC-Xu/OnePiece/blob/main/README.zh-CN.md#试一试)**<br>
打开 C++ / Qt 工作台，点击黄色的「运行轮廓示例」。逐步提高阈值，圆、横条和圆角矩形会依次消失。自动测试会加载编译后的 DLL 检查四组轮廓数量。另有一个可拖动滑条的 [Qt Quick 边缘检测示例](https://github.com/KangC-Xu/OnePiece/blob/main/examples/qml-canny/README.zh-CN.md)。

**[测到的高度差有多少来自台面倾斜？](https://github.com/KangC-Xu/OnePiece/blob/main/experiments/README.zh-CN.md)**<br>
生成 192,921 个模拟点，拟合基准面，复算 50、80、110 µm 三个台阶高度。另一个[圆心定位实验](https://github.com/KangC-Xu/OnePiece/tree/main/experiments/vision)展示怎样从像素边缘拟合圆心，再换算为毫米坐标。

**[训练出的模型比简单基线好多少？](https://github.com/KangC-Xu/OnePiece/tree/main/experiments/models)**<br>
用四个数据集比较逻辑回归、岭回归和简单基线。先留出测试集，再在每个训练折内做预处理和调参。

## 工业视觉与测量

我负责视觉与测量算法、系统标定、软件架构、操作界面和设备联调。

- **定位与对齐。** 结合 OpenCV、HALCON、目标检测和几何拟合，建立图像特征、CAD 图纸与运动平台之间的坐标关系。
- **尺寸测量。** 从二维轮廓和三维点云中计算厚度、宽度、高度、间隙和平面度，检查拟合残差和缺失数据。
- **设备集成。** 将 C++ 算法封装为带 C 接口的动态库，用 Qt 实现相机、运动、光源与传感器标定工具，支持实时轮廓和结果复核。

以上公开实验采用合成数据或公开教学数据集。生产代码与现场检测数据保留在内部。

## 从训练到部署

[![标注图像、训练 YOLO、导出 ONNX，再用 C++ 细化定位](https://cdn.jsdelivr.net/gh/KangC-Xu/KangC-Xu@86231f3/assets/model-deployment.zh-CN.svg)](assets/model-deployment.zh-CN.svg)

我在 Docker 中训练和验证 YOLO 模型，导出 ONNX，通过 C++ 和 OpenCV DNN 运行检测，再用几何算法细化目标位置。OnePiece 公开的[分类示例](https://github.com/KangC-Xu/OnePiece/tree/main/plugins/deep_learning)使用 ONNX Runtime 和 MobileNet 风格的输入。

## AI 辅助研发

[![明确输入与预期结果，人工复核改动，再编译和回放](https://cdn.jsdelivr.net/gh/KangC-Xu/KangC-Xu@86231f3/assets/engineering-workflow.zh-CN.svg)](assets/engineering-workflow.zh-CN.svg)

我用 ChatGPT 和 Codex 理解代码、设计测试、复核改动。MCP 工具、代码知识图谱和 Markdown 项目笔记帮助我追溯跨会话的决定。代码改动通过编译、CTest、数据回放和界面检查来验证。

[**一次文件往返测试发现的问题**](https://github.com/KangC-Xu/OnePiece/blob/main/experiments/REVIEW.zh-CN.md) · 点云写成 float32 后，边界上的一列采样点改变了归属。这个小实验记录了怎样发现和解决它。

## 教育经历

**硕士 · 人工智能**<br>
英国安格利亚鲁斯金大学（Anglia Ruskin University，ARU）。

**本科 · 电气工程及其自动化**<br>
江苏理工学院。

## 联系方式

[xukangc.pro@gamil.com](mailto:xukangc.pro@gamil.com)
