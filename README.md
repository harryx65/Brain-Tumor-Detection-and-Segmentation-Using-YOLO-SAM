# 🧠 Brain Tumor Detection and Segmentation Using YOLO & SAM

This project is an AI-based medical imaging application that detects and segments brain tumors from brain scan images using YOLO for object detection and the Segment Anything Model (SAM) for accurate segmentation.
The project combines fast detection with precise segmentation to highlight tumor regions clearly.

---

## 🔍 Features
- Detects brain tumors using YOLO
- Segments tumor regions using SAM (Segment Anything Model)
- Works on medical brain scan images
- Visualizes detected and segmented tumor areas
- Designed and tested using Google Colab

---

## 🛠 Technologies Used
- Python
- YOLO (You Only Look Once)
- Segment Anything Model (SAM)
- OpenCV
- NumPy
- Google Colab

---

## ⚙️ How It Works
1. Brain scan images are provided as input
2. YOLO detects the tumor region in the image
3. The detected bounding box is passed to SAM
4. SAM performs precise segmentation of the tumor
5. The final output highlights the tumor area clearly

---

## 📂 Project Files
- `brain_tumor_detectiom(segmentation)_yolo` – Main Google Colab notebook
- `Input(Before_detection)` – Input brain scan image
- `Output(after_detection)` – Output images with detection and segmentation

---

## ▶️ How to Run the Project
1. Open the notebook (`brain_tumor_detectiom(segmentation)_yolo.ipynb`) in Google Colab
2. Install all required libraries when prompted
3. Upload or connect your brain scan images
4. Run all notebook cells step by step
5. View the detected and segmented tumor output

---

## 📌 Notes
- This project is for educational and research purposes only
- It is not intended for real medical diagnosis
- Performance depends on image quality and model accuracy

---

## 👤 Author
Muhammad Haris
