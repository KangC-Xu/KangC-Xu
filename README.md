# KangC Xu

English · [简体中文](README.zh-CN.md)

**Algorithm Engineer · Machine Vision, 3D Metrology & Applied AI**<br>
Suzhou, China

I build software that turns camera images and 3D scans into measurements. My work ranges from finding a mark in an image to calibrating a sensor and showing an operator why a part passed inspection.

**[OnePiece](https://github.com/KangC-Xu/OnePiece)** · [Download for Windows](https://github.com/KangC-Xu/OnePiece/releases/tag/v0.2.0) · [Run the Python experiments](https://github.com/KangC-Xu/OnePiece/tree/main/experiments)

[![Measuring a step by scanning the surface, skipping the edge and comparing the two levels](https://cdn.jsdelivr.net/gh/KangC-Xu/KangC-Xu@86231f3/assets/industrial-measurement.svg)](assets/industrial-measurement.svg)

## Three experiments you can run

**[What disappears when you raise the threshold?](https://github.com/KangC-Xu/OnePiece#try-the-experiment)**<br>
Open the C++ / Qt workbench and click the yellow sample button. The circle, bar and rounded rectangle disappear in turn. A test loads the actual DLLs and checks all four contour counts. There is also a [Qt Quick demo](https://github.com/KangC-Xu/OnePiece/tree/main/examples/qml-canny) for tuning Canny edges.

**[How much of a height reading comes from tilt?](https://github.com/KangC-Xu/OnePiece/tree/main/experiments/step-height)**<br>
Generate a synthetic scan with 192,921 points. Fit a reference plane and recover three step heights of 50, 80 and 110 µm. A [companion example](https://github.com/KangC-Xu/OnePiece/tree/main/experiments/vision) fits a circle at subpixel resolution and maps its center to millimeters.

**[Does the model beat a simple baseline?](https://github.com/KangC-Xu/OnePiece/tree/main/experiments/models)**<br>
Compare logistic regression and ridge regression with simple baselines on four datasets. I keep the test split separate and fit preprocessing within each training fold.

## Industrial vision and measurement

I work on image processing, calibration, measurement algorithms and the software that connects them to equipment.

- **Locate and align.** Combine OpenCV, HALCON and learned detection with geometric fitting. Map image features to CAD and motion-stage coordinates.
- **Measure.** Use 2D profiles and 3D point clouds to check thickness, width, height, gaps and flatness. Inspect residuals and flag missing data.
- **Integrate.** Package C++ algorithms behind C interfaces. Build Qt tools for camera setup, motion, lighting, sensor calibration, live profiles and result review.

The examples above use synthetic inputs or public teaching datasets. Production code and inspection data stay private.

## From training to deployment

[![Annotate images, train YOLO, export ONNX and refine the center in C++](https://cdn.jsdelivr.net/gh/KangC-Xu/KangC-Xu@86231f3/assets/model-deployment.svg)](assets/model-deployment.svg)

I train and validate YOLO models in Docker, export to ONNX and use OpenCV DNN in C++ for detection. Geometry then refines the location inside the detected region. The public OnePiece [classification example](https://github.com/KangC-Xu/OnePiece/tree/main/plugins/deep_learning) uses ONNX Runtime and a MobileNet-style input.

## AI-assisted engineering

[![Define an expected result, review the change and replay the test](https://cdn.jsdelivr.net/gh/KangC-Xu/KangC-Xu@86231f3/assets/engineering-workflow.svg)](assets/engineering-workflow.svg)

I use ChatGPT and Codex to explore code, draft tests and review changes. MCP tools, code graphs and Markdown project notes help me keep track of decisions across sessions. I check changes with builds, CTest, replay data and a visual review.

[**A small regression with a useful lesson**](https://github.com/KangC-Xu/OnePiece/blob/main/experiments/REVIEW.md) · Saving a point cloud as float32 changed which points fell inside a measurement region. The write-and-read test caught it.

## Education

**Master's · Artificial Intelligence**<br>
Anglia Ruskin University (ARU), United Kingdom.

**Bachelor's · Electrical Engineering and Automation**<br>
Jiangsu University of Technology.

## Contact

[xukangc.pro@gmail.com](mailto:xukangc.pro@gmail.com)
