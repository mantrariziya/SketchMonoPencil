# MantOS Sketch MonoPencil

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Tkinter](https://img.shields.io/badge/Tkinter-GUI-2563EB?style=for-the-badge&logo=python&logoColor=white)](https://docs.python.org/3/library/tkinter.html)
[![OpenCV](https://img.shields.io/badge/OpenCV-CV2-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org/)
[![Pillow](https://img.shields.io/badge/Pillow-Imaging-059669?style=for-the-badge&logo=python&logoColor=white)](https://python-pillow.org/)

An OpenCV + Tkinter photo-to-pencil-sketch application with live side-by-side preview and high-resolution sketch export.

![MantOS Sketch MonoPencil Preview](screenshots/preview.png)

---

## Why This Project?

Basic threshold filters produce harsh binary edges instead of realistic graphite shading.

* Uses OpenCV grayscale inversion, `(21, 21)` Gaussian blur, and `cv2.divide(..., scale=256.0)` color-dodge blending for authentic pencil texture.
* Displays original vs generated sketch side-by-side in a responsive window before saving.

---

## Features

| Feature | Description | Status |
|---|---|---|
| Color-Dodge Pencil Filter | Produces smooth graphite shading using OpenCV grayscale, Gaussian blur, and division blending. | Complete |
| Live Canvas Preview | Scales and renders the generated pencil sketch directly inside the app window. | Complete |
| Export Output Image | Saves high-resolution sketch output via OpenCV (`cv2.imwrite`). | Complete |

---

## Tech Stack & Dependencies

| Layer | Technology | Purpose |
|---|---|---|
| Core GUI | Python `tkinter` (`filedialog`, `messagebox`) | Image picker, preview canvas, export trigger, and Help window |
| Computer Vision | `opencv-python` (`cv2`) | Grayscale transformation, Gaussian blur, and dodge-blend sketch synthesis |
| Display Rendering | `Pillow` (`Image`, `ImageTk`) | Aspect-preserving Tkinter canvas preview and app icon |

---

## Project Structure

```text
MantOS Sketch MonoPencil/
├── MantOS_Sketch_MonoPencil.py            # Application source & entry point
├── LICENSE                                # MIT License
├── README.md                             
├── .gitignore                            
├── assets/
│   └── icons/
│       └── my_icon.ico
├── docs/
│   ├── HOW_TO_USE.txt
│   └── LICENSE.txt
├── MantOS - Sketch MonoPencil Setup.exe # Signed Windows installer
└── screenshots/
    └── preview.png
```

---

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/mantrariziya/SketchMonoPencil.git
   cd SketchMonoPencil
   ```
2. Install required Python packages:
   ```bash
   pip install opencv-python pillow
   ```
3. Run the application:
   ```bash
   python MantOS_Sketch_MonoPencil.py
   ```
4. Optional (Windows): Install via `MantOS - Sketch MonoPencil Setup.exe` (also available in **Releases**).

---

## Author

Mantra Riziya

[![Portfolio](https://img.shields.io/badge/Portfolio-mantos.in-22D3EE?style=flat&logo=googlechrome&logoColor=white)](https://mantos.in)
[![GitHub](https://img.shields.io/badge/GitHub-mantrariziya-181717?style=flat&logo=github)](https://github.com/mantrariziya)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mantra--riziya-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/mantra-riziya-7aa1752b6)
[![Email](https://img.shields.io/badge/Email-riziyamantra@gmail.com-D14836?style=flat&logo=gmail)](mailto:riziyamantra@gmail.com)

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
