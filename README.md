# Image Booster API

A powerful image enhancement API built with FastAPI to upscale and enhance images from low to high quality using advanced interpolation and enhancement techniques.

## Features

- 🚀 Image upscaling using advanced bicubic interpolation and OpenCV
- 📸 Support for multiple image formats (JPG, PNG, WEBP, BMP, TIFF)
- ⚡ Fast processing with async operations
- 🎨 High-quality image enhancement with sharpening and contrast adjustment
- 📊 RESTful API with automatic documentation

## System Requirements

- Python 3.8+
- 8GB RAM (minimum)
- macOS, Linux, or Windows

## Installation

1. Create and activate virtual environment:
```bash
python3 -m venv venv
source venv/bin/activate  # On macOS/Linux
# or
venv\Scripts\activate  # On Windows
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

1. Start the server:
```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

2. Access the API documentation:
```
http://localhost:8000/docs
```

## API Endpoints

### POST /api/v1/enhance
Upload and enhance an image

**Parameters:**
- `file`: Image file (multipart/form-data)
- `scale`: Upscaling factor (2 or 4, default: 4)

**Response:**
- Enhanced image file

### GET /api/v1/health
Check API health status

## Project Structure

```
imagebooster/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── config.py
│   ├── api/
│   │   ├── __init__.py
│   │   └── v1/
│   │       ├── __init__.py
│   │       └── endpoints/
│   │           ├── __init__.py
│   │           └── enhance.py
│   ├── core/
│   │   ├── __init__.py
│   │   └── image_processor.py
│   └── models/
│       ├── __init__.py
│       └── schemas.py
├── uploads/
├── outputs/
├── requirements.txt
└── README.md
```

## License

MIT License
# image-enhancer-tool
