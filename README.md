# Potato Disease Classification

A deep learning application for classifying potato diseases using Convolutional Neural Networks (CNNs). This project consists of a FastAPI backend, React frontend, and a trained TensorFlow model for detecting Early Blight, Late Blight, and Healthy potato plants.

## Project Structure

```
Potato-Disease-Classification-main/
├── api/                          # FastAPI backend
│   ├── main.py                   # Main FastAPI application
│   ├── main_approach1.py         # Alternative implementation
│   ├── DockerFile                # Docker configuration
│   └── requirements.txt          # Python dependencies
├── frontend/                     # React frontend
│   ├── public/                   # Static assets
│   ├── src/                      # React source code
│   ├── package.json              # Node.js dependencies
│   └── yarn.lock                 # Yarn lock file
├── model/                        # Trained models
│   └── saved_models/
│       └── 1/                    # Model version 1
├── training/                     # Training notebooks and data
│   ├── dataset/                  # Organized dataset
│   │   ├── train/                # Training data
│   │   ├── test/                 # Test data
│   │   └── val/                  # Validation data
│   ├── PlantVillagePotato/       # Raw dataset
│   ├── training_potato.ipynb     # Main training notebook
│   └── training_potato_image_data_generator.ipynb  # Data generator notebook
├── test_images_from_internet/    # Sample test images
├── potatoes.h5                   # Pre-trained model file
├── models.config                 # TensorFlow Serving configuration
└── README.md                     # This file
```

## Features

- **Disease Classification**: Detects Early Blight, Late Blight, and Healthy potato plants
- **Web Interface**: User-friendly React frontend for image upload and classification
- **REST API**: FastAPI backend for model inference
- **Docker Support**: Containerized deployment option
- **TensorFlow Serving**: Production-ready model serving

## Prerequisites

- Python 3.7+
- Node.js 14+
- TensorFlow 2.x
- Docker (optional, for TensorFlow Serving)

## Setup Instructions

### Backend Setup (FastAPI)

1. **Install Python dependencies**:
   ```bash
   cd api
   pip install -r requirements.txt
   ```

2. **Required Python packages**:
   - streamlit
   - google-generativeai
   - python-dotenv
   - fastapi
   - uvicorn
   - PyPDF2
   - python-multipart
   - tensorflow
   - numpy

### Frontend Setup (React)

1. **Install Node.js dependencies**:
   ```bash
   cd frontend
   npm install
   # or
   yarn install
   ```

2. **Frontend dependencies**:
   - React 17.0.2
   - Material-UI 4.11.4
   - Axios for API calls
   - Material-UI Dropzone for file uploads

### Environment Configuration

1. **Create environment file** (if not exists):
   ```bash
   cd frontend
   cp .env.example .env
   ```

2. **Update API URL** in `.env`:
   ```
   REACT_APP_API_URL=http://localhost:8000
   ```

## Running the Application

### Option 1: FastAPI Only

1. **Start the API server**:
   ```bash
   cd api
   uvicorn main:app --reload --host 0.0.0.0 --port 8000
   ```

2. **Start the frontend**:
   ```bash
   cd frontend
   npm start
   ```

3. **Access the application**:
   - Frontend: http://localhost:3000
   - API: http://localhost:8000
   - API Docs: http://localhost:8000/docs

### Option 2: With TensorFlow Serving

1. **Update models.config** (if needed):
   ```bash
   # Ensure the base_path points to your model directory
   # Current configuration: /Potato-Disease-Classification/model/saved_models
   ```

2. **Start TensorFlow Serving**:
   ```bash
   docker run -t --rm -p 8501:8501 \
     -v "$(pwd):/Potato-Disease-Classification" \
     tensorflow/serving \
     --rest_api_port=8501 \
     --model_config_file=/Potato-Disease-Classification/models.config
   ```

3. **Start FastAPI with TF Serving**:
   ```bash
   cd api
   uvicorn main_approach1:app --reload --host 0.0.0.0 --port 8000
   ```

4. **Start the frontend**:
   ```bash
   cd frontend
   npm start
   ```

## Model Training

### Dataset Preparation

1. **Download the PlantVillage dataset** from [Kaggle](https://www.kaggle.com/arjuntejaswi/plant-village)
2. **Extract potato-related folders** to `training/PlantVillagePotato/`
3. **Organize the dataset** into train/test/val splits

### Training Process

1. **Open Jupyter Notebook**:
   ```bash
   cd training
   jupyter notebook
   ```

2. **Run the training notebook**:
   - Open `training_potato.ipynb`
   - Update dataset paths in cell #2
   - Execute all cells sequentially

3. **Save the trained model**:
   - Copy the generated model to `model/saved_models/`
   - Update version number as needed

## API Endpoints

- `POST /predict`: Upload and classify potato disease images
- `GET /health`: Health check endpoint
- `GET /docs`: Interactive API documentation (Swagger UI)

## Model Information

- **Architecture**: Convolutional Neural Network (CNN)
- **Classes**: 3 (Early Blight, Late Blight, Healthy)
- **Input**: RGB images
- **Output**: Disease classification with confidence scores

## Testing

Use the sample images in `test_images_from_internet/` to test the classification:
- `early_blight_1.jpg`: Early blight sample
- `late_blight_1.jpg`: Late blight sample

## Deployment

### Docker Deployment

1. **Build the API container**:
   ```bash
   cd api
   docker build -t potato-disease-api .
   ```

2. **Run the container**:
   ```bash
   docker run -p 8000:8000 potato-disease-api
   ```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is open source and available under the [MIT License](LICENSE).

## Acknowledgments

- PlantVillage dataset from Kaggle
- TensorFlow and FastAPI communities
- React and Material-UI for the frontend framework
