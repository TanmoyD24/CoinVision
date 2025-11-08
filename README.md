# 🪙 CoinVision: A Multi-Stage Segment & Coin Detection

**CoinVision** is a multi-stage image segmentation and object detection pipeline implemented in **Python** using **OpenCV** and **Matplotlib**.  
It processes input images through successive steps — global and adaptive thresholding, color clustering, morphological transforms, distance mapping, and watershed segmentation — to isolate and label individual **coin-like objects** with high precision.

---

## 🚀 Features

- 🧠 **Multi-Stage Segmentation** with adaptive image processing techniques  
- 🎨 **Color Clustering** to enhance regional separation  
- ⚙️ **Morphological Operations** for noise cleanup and contour refinement  
- 💧 **Watershed Segmentation** for precise boundary extraction  
- 🪞 **Coin Detection & Labeling** for visual verification  
- 📊 **Visualization Support** using Matplotlib at every key stage  

---

## 🧰 Tech Stack

- **Python 3.8+**
- **OpenCV** (`cv2`)
- **NumPy**
- **Matplotlib**
- *(Optional)* Scikit-image / SciPy (for advanced processing)

---

## 🖼️ Pipeline Overview

1. **Image Input** – Load and resize input image  
2. **Preprocessing** – Convert to grayscale, apply Gaussian blur for noise reduction  
3. **Thresholding** – Apply global and adaptive thresholding to extract coin regions  
4. **Color Clustering (K-Means)** – Refine object separation based on dominant colors  
5. **Morphological Operations** – Erosion and dilation to clean up segmented masks  
6. **Distance Transformation** – Identify object centers for segmentation  
7. **Watershed Segmentation** – Precisely delineate overlapping coins  
8. **Contour Detection & Labeling** – Draw contours and assign unique IDs  
9. **Visualization** – Display all intermediate and final outputs using Matplotlib  

---

## 🎓 Usage

### ▶️ Run the Notebook
```bash
jupyter notebook main.ipynb
### ▶️ Run the as a Python Script
```bash
python main.py

## 📂 Input Directory

Place your test images inside the `/sample` folder:
sample/
├── coins1.jpg
├── coins2.png
└── test_sample.jpeg

---

## 🪙 Output

The system displays step-by-step visualizations:

- **Thresholded image masks**  
- **Clustered color regions**  
- **Segmented & labeled coins**  
- **Final annotated image** with boundaries and labels  
## 🪙 Example Output

![CoinVision Output](sample/image.png)


## 📊 Evaluation & Metrics

While **CoinVision** is primarily a visualization-based system, you can evaluate its performance based on:

- 🧮 **Detection Accuracy** — Correctly detected vs. missed coins  
- 🎯 **Segmentation Precision** — Accuracy of object boundaries  
- 💡 **Robustness** — Stability under varying lighting and background conditions  
- ⚡ **Processing Speed** — Time taken per frame or image  

---

## 🔍 Algorithmic Details

| Stage            | Technique           | Purpose                     |
| ---------------- | ------------------- | --------------------------- |
| Preprocessing    | Gaussian Blur       | Reduces image noise         |
| Thresholding     | Global + Adaptive   | Extracts foreground         |
| Color Clustering | K-Means             | Enhances region separation  |
| Morphology       | Erosion/Dilation    | Cleans binary mask          |
| Distance Map     | Euclidean Transform | Locates coin centers        |
| Segmentation     | Watershed Algorithm | Separates overlapping coins |
| Detection        | cv2.findContours()  | Identifies and labels coins |

---

##  Results & Findings

- Accurately separates **touching and overlapping coins**  
- Performs consistently across **different lighting conditions**  
- Visualizes each step for **interpretability and debugging**  
- Lightweight, fast, and **easy to customize**  

### Sample Behavior
🟩 Segmentation outlines drawn around each coin  
🟦 Clear differentiation between coins and background  
⚪ Handles multiple sizes, shapes, and metallic reflections  

---

## ⚠️ Limitations & Future Work

### 🔻 Limitations
- Sensitive to **reflections and strong shadows**  
- Struggles with **transparent or reflective coins**  
- Merging occurs under **heavy occlusion**  

### 🔺 Future Improvements
- Integrate **Deep Learning-based models** (e.g., U-Net, Mask R-CNN)  
- Add **automatic coin counting and sizing** features  
- Extend to **currency classification** (e.g., denomination recognition)  
- Enable **real-time video inference** for live coin detection  

---

## 🧪 Contributing

We welcome contributions!  

1. **Fork** this repository  
2. **Create** a new branch for your feature or fix  
3. **Commit** your changes  
4. **Open a Pull Request**

Please ensure:
- Your code is clean and well-documented  
- Any new dependencies are added to `requirements.txt`  
- The README is updated to reflect new features  

---

## 📎 Repository

🔗 **GitHub Repository:** [TanmoyD24/CoinVision](https://github.com/TanmoyD24/CoinVision)
