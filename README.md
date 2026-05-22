# OMR Sheet Scanner 📄

## 📌 Project Overview
This is an early-stage version of an OMR (Optical Mark Recognition) system developed using Python and OpenCV for learning and practice purposes.

The system detects multiple-choice answer sheets, recognizes marked answers, and calculates the final score automatically.

---

## ⚙️ Features
- Detects answer sheet using contour detection
- Applies perspective transformation (warping)
- Extracts marked answers from bubbles
- Compares answers with correct key
- Calculates final grade automatically
- Displays processing steps visually

---

## 🛠️ Technologies Used
- Python
- OpenCV
- NumPy

---

## 🧠 How It Works
1. Load image or webcam feed  
2. Preprocessing (grayscale, blur, edge detection)  
3. Detect contours and locate answer sheet  
4. Apply perspective warp  
5. Split sheet into answer boxes  
6. Detect filled bubbles  
7. Compare with correct answers  
8. Display final score

---

## 📊 Output
- Scanned answer sheet visualization  
- Detected answers overlay  
- Final score percentage  

---

## 📝 Note
This is an early-stage version of the project developed for learning and experimentation purposes.

---

## 👩‍💻 Author
Haneen Elabd  
AI Student | Computer Vision Enthusiast
