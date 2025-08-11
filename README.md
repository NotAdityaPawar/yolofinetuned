# YOLO Fine-tuning for Document Layout Analysis

A project for fine-tuning YOLO models to detect document elements (text, images, tables) from research papers.

## Project Structure

```
yolofinetuned/
├── papers/                 # Original PDF files
├── raw_images/            # Extracted images from PDFs
├── annotations/           # JSON annotation files
├── yolo_dataset/          # YOLO-formatted dataset
│   ├── images/           # Training images
│   ├── labels/           # YOLO label files
│   └── dataset.yaml      # Dataset configuration
├── script.ipynb          # Data preprocessing notebook
└── training.ipynb        # Model training notebook
```

## Classes

- **text** (class 0): Text regions
- **image** (class 1): Figures and images  
- **table** (class 2): Tables and structured data

## Requirements

```bash
pip install pdf2image pypdf opencv-python
```

## Usage

### 1. PDF to Images
```python
from pdf2image import convert_from_path
images = convert_from_path(pdf_path, dpi=300)
```

### 2. Convert Annotations to YOLO Format
```python
label_map = {"text": 0, "image": 1, "table": 2}
# Converts JSON annotations to YOLO format (class x_center y_center width height)
```

### 3. Dataset Structure
- Images: `yolo_dataset/images/`
- Labels: `yolo_dataset/labels/`
- Config: `yolo_dataset/dataset.yaml`

## Dataset Statistics

- **Total Images**: 57 annotated document pages
- **Source Papers**: 5 research papers from arXiv
- **Classes**: 3 (text, image, table)

## Files

- `script.ipynb`: PDF processing and dataset preparation
- `training.ipynb`: YOLO model training
- `dataset.yaml`: YOLO dataset configuration