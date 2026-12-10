# License Plate Detection and OCR

A beginner-friendly computer-vision project that uses **OpenCV** to detect and crop a likely vehicle license-plate region. An optional **Tesseract OCR** step attempts to read the characters.

## Repository structure

```text
license-plate-recognition/
├── data/
│   ├── sample_images/
│   │   ├── car_front_1.png
│   │   └── car_front_2.jpg
│   └── sample_crops/
│       └── license_plate_crop_example.png
├── notebooks/
│   └── license_plate_detection_ocr.ipynb
├── outputs/                 # Generated results (not committed)
├── src/                     # Place reusable Python modules here
├── .gitignore
├── README.md
└── requirements.txt
```

## Features

- Load and display vehicle images.
- Convert images to grayscale and apply bilateral filtering.
- Detect edges with the Canny algorithm.
- Find and rank contours to identify a likely four-sided plate region.
- Crop and save the candidate plate.
- Optionally run Tesseract OCR on the cropped region.

## Requirements

- Python 3.9+
- OpenCV
- Matplotlib
- Jupyter
- Optional: Tesseract OCR application and `pytesseract` Python package

## Setup

From the repository root:

```bash
python -m venv .venv
```

Activate the environment:

**Windows PowerShell**
```powershell
.venv\\Scripts\\Activate.ps1
```

**macOS/Linux**
```bash
source .venv/bin/activate
```

Install Python dependencies:

```bash
pip install -r requirements.txt
```

If you want the optional OCR step, install the Tesseract OCR application for your operating system as well. On Windows, configure the executable path in the optional OCR cell if Tesseract is not on PATH.

## Run the notebook

```bash
jupyter notebook
```

Open `notebooks/license_plate_detection_ocr.ipynb` and run the cells from top to bottom.

The notebook uses a relative path to the sample image. Run it from the repository root or from the `notebooks` directory.

## Important limitations

This is a classical contour-based demonstration, not a production-ready license-plate detector. It can fail when plates are small, tilted, blurred, occluded, poorly lit, or visually similar to other rectangular regions. OCR accuracy also depends on image quality and Tesseract configuration.

## Suggested next improvements

- Add more varied vehicle and plate images.
- Improve candidate selection using plate aspect ratio and image preprocessing.
- Compare the contour approach with an object-detection model such as YOLO.
- Evaluate OCR accuracy against known ground-truth plate text.
