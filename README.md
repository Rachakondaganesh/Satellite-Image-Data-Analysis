# 🛰️ Satellite Image Processing using Python

This project demonstrates **image processing techniques on satellite imagery** using Python. It focuses on pixel-level manipulations, color-based masking, and region highlighting to extract meaningful information such as **altitude, slope, and aspect** from RGB layers.

---

## 📘 Overview

The project uses a **WIFIRE satellite image** and performs several image processing operations such as:

* Displaying image structure and RGB layers
* Changing pixel values and ranges
* Filtering pixels based on intensity
* Applying row and column operations
* Masking the image in circular and upper-half regions
* Highlighting features using RGB thresholding

Each color channel represents a physical attribute:

* **Red** → Altitude
* **Green** → Slope
* **Blue** → Aspect

---

## 🧠 Key Concepts

1. **NumPy Array Manipulation** — Handling image data as a 3D array
2. **Masking & Filtering** — Isolating specific regions and colors
3. **Color Thresholding** — Detecting features by pixel intensity
4. **Matplotlib Visualization** — Displaying processed results step-by-step

---

## ⚙️ Technologies Used

* **Python 3.x**
* **NumPy**
* **Matplotlib**
* **ImageIO**
* **Scikit-Image (skimage)**
* **SciPy**

---

## 🧩 Steps Performed

1. Load and visualize a satellite image
2. Explore image properties (shape, size, mean, pixel range)
3. Modify color ranges and observe changes
4. Filter out low-intensity pixels
5. Create diagonal and circular masks
6. Highlight high-altitude (Red), high-slope (Green), and high-aspect (Blue) regions
7. Combine color masks for composite analysis

---

## 🖼️ Example Results

* **White block region:** Modified pixel intensity
* **Diagonal white line:** Row-column patterning
* **Circular & Half masks:** Focused masking areas
* **Color thresholding:** Emphasized topographical variations

---

## 📂 Project Structure

```
satellite_image_project/
│
├── satellite_image_processing.py     # Main project script
├── satellite.image.png               # Input image (replace with your file path)
├── README.md                         # Project documentation
└── Images/
    └── figure.png                    # Sample figure (optional)
```

---

## 🚀 How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/<your-username>/satellite-image-processing.git
   cd satellite-image-processing
   ```

2. Install dependencies:

   ```bash
   pip install numpy matplotlib imageio scikit-image scipy
   ```

3. Run the script:

   ```bash
   python satellite_image_processing.py
   ```

4. View the generated plots after each processing step.

---

## 📈 Future Enhancements

* Automate detection of geographic features
* Apply segmentation and clustering for terrain classification
* Integrate geospatial libraries (e.g., Rasterio, GDAL)
* Build an interactive dashboard in Streamlit or Power BI

---

## 👤 Author

**Rachakonda Ganesh**
📧 [rachakondaganesh60@gmail.com]
🔗 [https://github.com/Rachakondaganesh]
🔗 [https://www.linkedin.com/in/rachakonda-ganesh-2782452a8]

---

## 🏁 Conclusion

This project showcases **fundamental satellite image manipulation and visualization** using Python. It provides a strong foundation for more advanced geospatial and remote sensing applications such as **terrain analysis**, **land classification**, and **environmental monitoring**.
