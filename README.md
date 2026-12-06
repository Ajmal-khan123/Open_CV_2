# Open_CV_2
Image_color_circle_and_writing text on image


# OpenCV Image Drawing & Text Overlay

A Jupyter Notebook demonstrating basic image annotations using Python and OpenCV (`cv2`), specifically drawing geometric shapes and adding text overlays to an image.

---

## 📋 Overview

This project covers two core OpenCV operations on a local image (`for_circle.png`):
1. **Drawing a Circle:** Places a colored circle at specific `(x, y)` coordinates using `cv2.circle()`.
2. **Adding Text:** Renders custom text onto the image using `cv2.putText()`.

---

## 🛠️ Prerequisites

Make sure you have Python installed along with the OpenCV library and Jupyter Notebook.

### Installation

Install the required dependencies using `pip`:

```bash
pip install opencv-python jupyter
```

---

## 📂 Project Structure

```text
├── Image_Transformation_NUDzhp.ipynb   # Main Jupyter Notebook with code cells
└── for_circle.png                      # Input image file (required in the same directory)
```

---

## 🚀 Usage

1. Place your target image named **`for_circle.png`** in the same directory as the notebook.
2. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
3. Open `Image_Transformation_NUDzhp.ipynb` and run the cells sequentially.
4. A desktop window titled **`Drawing_Circle`** will pop up displaying the modified image.
5. Press **any key** while the image window is active to close it cleanly (`cv2.waitKey(0)`).

---

## 🔍 Code Breakdown

* **Error Handling:** Checks `if show_image is None:` to verify the image file exists before applying transformations.
* **Circle Parameters (`cv2.circle`):**
  * **Center:** `(210, 78)`
  * **Radius:** `50` pixels
  * **Color (BGR):** `(201, 10, 230)` (Magenta/Pink)
  * **Thickness:** `5` px
* **Text Parameters (`cv2.putText`):**
  * **Text:** `"Are Ready to start the python with us---------"`
  * **Origin:** `(100, 80)`
  * **Font:** `cv2.FONT_HERSHEY_SIMPLEX` (Scale: `1.4`, Thickness: `2`)

---

## 📝 Notes

* **Google Colab / Headless Environments:** `cv2.imshow()` opens a native OS GUI window and will crash in cloud environments like Google Colab or headless servers. Use `matplotlib.pyplot.imshow()` instead if running remotely.
* **Color Format:** OpenCV reads and draws colors in **BGR** (Blue, Green, Red) format rather than standard RGB.
