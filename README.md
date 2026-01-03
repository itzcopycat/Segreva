# Segreva
Segreva is an AI-powered waste segregation prototype that applies CNN-based image classification to analyze waste images. Using a MobileNet CNN model, the system generates object-level predictions which are mapped to waste categories such as recyclable, biodegradable, and hazardous, demonstrating intelligent waste management concepts.
# Segreva - CNN Waste Classification System
## Complete Setup and Deployment Guide

---

## 📋 Table of Contents
1. [System Requirements](#system-requirements)
2. [Dataset Preparation](#dataset-preparation)
3. [Backend Setup (Python/Flask)](#backend-setup)
4. [Model Training](#model-training)
5. [Frontend Setup (React)](#frontend-setup)
6. [Running the Application](#running-the-application)
7. [Deployment](#deployment)
8. [Troubleshooting](#troubleshooting)

---

## 🖥️ System Requirements

### Hardware
- **Minimum**: 8GB RAM, 4 CPU cores
- **Recommended**: 16GB RAM, GPU (NVIDIA CUDA-compatible for faster training)
- **Storage**: 5GB+ free space for dataset and models

### Software
- Python 3.8+
- Node.js 14+
- npm or yarn
- CUDA Toolkit (optional, for GPU training)

---

## 📊 Dataset Preparation

### 1. Dataset Structure
Create the following folder structure:

```
waste-classification/
├── dataset/
│   ├── train/
│   │   ├── biodegradable/
│   │   ├── recyclable/
│   │   ├── non_biodegradable/
│   │   └── hazardous/
│   ├── validation/
│   │   ├── biodegradable/
│   │   ├── recyclable/
│   │   ├── non_biodegradable/
│   │   └── hazardous/
│   └── test/
│       ├── biodegradable/
│       ├── recyclable/
│       ├── non_biodegradable/
│       └── hazardous/
```

### 2. Collect Images
- **Minimum**: 200 images per category (800 total)
- **Recommended**: 1000+ images per category (4000+ total)
- **Image requirements**: 
  - Various angles and lighting conditions
  - Different backgrounds
  - Mix of close-up and distant shots
  - JPEG or PNG format

### 3. Dataset Sources
- **Kaggle Datasets**: Search for "waste classification dataset"
- **RealWaste Dataset**: https://github.com/pedropro/RealWaste
- **TACO Dataset**: http://tacodataset.org/
- **TrashNet**: https://github.com/garythung/trashnet
- **Custom Collection**: Use your phone camera

### 4. Data Split
- Training: 70% (700 images per category)
- Validation: 20% (200 images per category)
- Testing: 10% (100 images per category)

---

## 🐍 Backend Setup

### 1. Create Python Virtual Environment

```bash
# Create project directory
mkdir waste-classification
cd waste-classification

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows
venv\Scripts\activate
# Mac/Linux
source venv/bin/activate
```

### 2. Install Dependencies

Create `requirements.txt`:

```txt
tensorflow==2.15.0
keras==2.15.0
flask==3.0.0
flask-cors==4.0.0
numpy==1.24.3
pillow==10.1.0
matplotlib==3.8.2
scikit-learn==1.3.2
```

Install packages:

```bash
pip install -r requirements.txt
```

### 3. Setup Project Structure

```
waste-classification/
├── dataset/              # Your images
├── models/              # Saved models
├── train_model.py       # Training script
├── api_server.py        # Flask API
├── requirements.txt
└── venv/
```

---

## 🎓 Model Training

### 1. Prepare Training Script
Save the CNN training code as `train_model.py`

### 2. Train the Model

```bash
# Activate virtual environment
source venv/bin/activate  # or venv\Scripts\activate on Windows

# Run training
python train_model.py
```

### 3. Training Options

**Quick Training (Testing)**:
```python
EPOCHS = 10
use_transfer_learning = True
```

**Full Training (Production)**:
```python
EPOCHS = 50
use_transfer_learning = True  # or False for custom CNN
```

### 4. Monitor Training
- Watch for overfitting (validation loss increasing while training loss decreases)
- Best model saved automatically as `waste_classifier_best.h5`
- Training plots saved as `training_history.png`

### 5. Expected Results
- **Training Accuracy**: 95%+
- **Validation Accuracy**: 90%+
- **Training Time**: 
  - With GPU: 1-3 hours
  - Without GPU: 5-10 hours

---

## ⚛️ Frontend Setup

### 1. Create React App

```bash
# Navigate to project root
cd waste-classification

# Create React app
npx create-react-app frontend
cd frontend

# Install dependencies
npm install lucide-react
```

### 2. Setup Project Structure

```
frontend/
├── public/
├── src/
│   ├── App.js            # Main app component
│   ├── index.js
│   └── index.css
└── package.json
```

### 3. Configure CORS
The React app will run on `http://localhost:3000`
The Flask API will run on `http://localhost:5000`

In `api_server.py`, CORS is already configured:
```python
CORS(app)  # Allows requests from React app
```

---

## 🚀 Running the Application

### Step 1: Start Backend Server

```bash
# Terminal 1: Navigate to project root
cd waste-classification
source venv/bin/activate  # Activate virtual environment

# Start Flask server
python api_server.py
```

Server will start on `http://localhost:5000`

### Step 2: Start Frontend

```bash
# Terminal 2: Navigate to frontend
cd waste-classification/frontend

# Start React app
npm start
```

App will open on `http://localhost:3000`

### Step 3: Test the Application

1. Open `http://localhost:3000` in your browser
2. Click "Upload Image" or "Use Camera"
3. Select a waste image
4. View the AI classification results

---

## 🌐 Deployment

### Option 1: Local Network Deployment

**Backend**:
```bash
# In api_server.py, change:
app.run(host='0.0.0.0', port=5000)
```

**Frontend**:
```javascript
// In App.js, change API_BASE_URL to your server IP:
const API_BASE_URL = 'http://192.168.1.XXX:5000/api';
```

### Option 2: Cloud Deployment (Heroku)

**Backend (Heroku)**:

1. Create `Procfile`:
```
web: gunicorn api_server:app
```

2. Add to `requirements.txt`:
```
gunicorn==21.2.0
```

3. Deploy:
```bash
heroku create waste-classifier-api
git push heroku main
```

**Frontend (Vercel/Netlify)**:

1. Build production version:
```bash
npm run build
```

2. Deploy to Vercel:
```bash
npm install -g vercel
vercel
```

### Option 3: Docker Deployment

Create `Dockerfile` for backend:
```dockerfile
FROM python:3.9
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "api_server.py"]
```

Create `docker-compose.yml`:
```yaml
version: '3'
services:
  backend:
    build: .
    ports:
      - "5000:5000"
    volumes:
      - ./models:/app/models
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
```

---

## 🔧 Troubleshooting

### Common Issues

**1. Model Not Loading**
```
Error: Model file not found
Solution: Ensure 'waste_classifier_best.h5' exists in project root
```

**2. CORS Error**
```
Error: Access blocked by CORS policy
Solution: Check Flask CORS configuration and API_BASE_URL in React
```

**3. Low Accuracy**
```
Problem: Model accuracy < 80%
Solutions:
- Collect more training data
- Balance dataset (equal images per category)
- Increase training epochs
- Use data augmentation
```

**4. Camera Not Working**
```
Error: Camera access denied
Solution: Allow camera permissions in browser settings
HTTPS required for camera on deployed sites
```

**5. Out of Memory During Training**
```
Error: ResourceExhaustedError
Solutions:
- Reduce batch size (try BATCH_SIZE = 16)
- Use MobileNetV2 (lighter model)
- Close other applications
```

### Performance Optimization

**1. Faster Predictions**
- Use MobileNetV2 (lighter model)
- Reduce image size
- Use GPU for inference

**2. Better Accuracy**
- Collect more diverse images
- Use transfer learning
- Fine-tune hyperparameters
- Ensemble multiple models

**3. Lower Memory Usage**
- Use smaller batch sizes
- Reduce model complexity
- Clear session between predictions

---

## 📈 Model Improvement Tips

### 1. Data Quality
- ✅ High-resolution images
- ✅ Various lighting conditions
- ✅ Different angles and distances
- ✅ Real-world scenarios

### 2. Training Techniques
- **Data Augmentation**: Rotation, flipping, zooming
- **Transfer Learning**: Use pre-trained models
- **Learning Rate Scheduling**: Reduce LR on plateau
- **Early Stopping**: Prevent overfitting

### 3. Model Architecture
- **Start Simple**: Basic CNN first
- **Add Complexity**: More layers if needed
- **Regularization**: Dropout, batch normalization
- **Experiment**: Try different architectures

---

## 🎯 Next Steps

1. **Collect Dataset**: Gather 1000+ images per category
2. **Train Model**: Run `train_model.py`
3. **Test API**: Start Flask server and test predictions
4. **Launch App**: Start React frontend
5. **Iterate**: Improve based on results

---

## 📞 Support

- **GitHub Issues**: Create issue for bugs
- **Documentation**: Check TensorFlow docs
- **Community**: Stack Overflow, Reddit r/MachineLearning

---

## 📄 License

This project is open source and available under MIT License.

---

## 👥 Credits

Created by Team AIScavenger
AI Hackathon 2025 - Brainware University

Technologies Used:
- TensorFlow/Keras for CNN model
- Flask for REST API
- React for frontend
- MobileNetV2 for transfer learning

---

**Happy Coding! 🚀**
