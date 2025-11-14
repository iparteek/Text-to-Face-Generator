# Text-to-Face Generator 🎨

A modern full-stack web application that generates realistic face images from text descriptions using a DCGAN (Deep Convolutional Generative Adversarial Network) model. Simply describe a face, and watch as AI brings it to life!

![React](https://img.shields.io/badge/React-18.3.1-blue)
![Python](https://img.shields.io/badge/Python-3.13-yellow)
![Flask](https://img.shields.io/badge/Flask-3.1.1-green)
![PyTorch](https://img.shields.io/badge/PyTorch-2.8.0-red)

## 🌟 Features

- **Text-to-Face Generation**: Convert textual descriptions into realistic face images
- **Interactive UI**: Modern, responsive interface built with React and Tailwind CSS
- **Admin Dashboard**: Track generation statistics and view history
- **Real-time Processing**: Fast face generation powered by PyTorch DCGAN
- **Dual Mode Interface**: Switch between user and admin views
- **Download Support**: Save generated images locally
- **RESTful API**: Clean Flask backend with CORS support

## 🎯 Demo

Enter descriptions like:
- "Young woman with high cheekbones, brown hair, and red lipstick"
- "Man with straight black hair, stubble beard, wearing a tie"
- "Female with blonde hair, round face, and glasses"
- "Male with pointy nose, short brown hair, and slight smile"

## 🏗️ Architecture

The project consists of two main components:

### Frontend (React)
- Modern React 18 application with hooks
- Tailwind CSS for styling
- Component-based architecture
- Real-time image display
- Responsive design

### Backend (Flask + PyTorch)
- Flask REST API
- DCGAN model for face generation
- Sentence transformers for text embedding (all-mpnet-base-v2)
- CORS-enabled for cross-origin requests
- Pre-trained model weights

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- Python 3.10+
- npm or yarn
- Git

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/iparteek/Text-to-Face_Generator.git
cd Text-to-Face_Generator
```

2. **Set up the Frontend**
```bash
cd Final
npm install
```

3. **Set up the Backend**
```bash
cd ../Main
pip install torch torchvision flask flask-cors sentence-transformers
```

### Running the Application

#### Run Both Servers

1. **Start the Backend Server** (Terminal 1)
```bash
cd Main
python backend.py
```
The Flask server will start on `http://127.0.0.1:5000`

2. **Start the Frontend Server** (Terminal 2)
```bash
cd Final
npm start
```
The React app will open at `http://localhost:3000`

## 📁 Project Structure

```
Text-to-Face_Generator/
├── Final/                          # Frontend React application
│   ├── public/
│   │   ├── index.html             # HTML template
│   │   ├── manifest.json          # PWA manifest
│   │   └── robots.txt
│   ├── src/
│   │   ├── components/
│   │   │   ├── LandingPage.jsx    # Welcome page
│   │   │   ├── AdminPage.jsx      # Admin dashboard
│   │   │   ├── InputSection.jsx   # Text input form
│   │   │   ├── ImageDisplaySection.jsx  # Image display
│   │   │   └── DownloadButton.jsx # Download functionality
│   │   ├── App.jsx                # Main app component
│   │   ├── App.css
│   │   ├── index.js               # Entry point
│   │   └── index.css              # Global styles
│   ├── package.json
│   ├── tailwind.config.js         # Tailwind configuration
│   └── postcss.config.js
│
├── Main/                          # Backend Flask application
│   ├── backend.py                 # Flask API server
│   ├── text_to_face_dcgan.py      # DCGAN model definition
│   ├── generator_50k.pth          # Pre-trained model weights (50k iterations)
│   └── README.md
│
├── .gitignore
└── README.md
```

## 🔧 API Endpoints

### Generate Face
- **URL**: `POST http://127.0.0.1:5000/generate-face/`
- **Content-Type**: `application/json`
- **Body**: 
```json
{
  "prompt": "Young woman with high cheekbones and brown hair"
}
```
- **Response**: PNG image file (image/png)

## 🛠️ Technologies Used

### Frontend
- **React 18.3.1** - UI framework
- **Tailwind CSS 3.4** - Utility-first CSS framework
- **PostCSS** - CSS processing
- **React Hooks** - State management

### Backend
- **Flask 3.1.1** - Lightweight web framework
- **PyTorch 2.8.0** - Deep learning framework
- **Torchvision 0.23.0** - Image processing utilities
- **Sentence Transformers 5.1.0** - Text embedding
- **Flask-CORS 6.0.1** - Cross-origin support

### AI Model
- **DCGAN** - Deep Convolutional GAN architecture
- **Sentence-BERT** - Text-to-embedding conversion (all-mpnet-base-v2)
- **Training Dataset** - CelebA

## 🎨 Model Details

- **Architecture**: DCGAN (Deep Convolutional Generative Adversarial Network)
- **Noise Size**: 100
- **Feature Size**: 128
- **Embedding Size**: 768
- **Reduced Dimension**: 256
- **Output Resolution**: 128x128 RGB images
- **Training Iterations**: 50,000
- **Text Encoder**: all-mpnet-base-v2

## 📝 Usage Examples

### Text Prompts
```
"Young woman with high cheekbones, brown hair, arched eyebrows, and red lipstick"
"Man with straight black hair, stubble beard, and wearing a tie, smiling"
"Woman with bushy eyebrows, black hair, big nose, and heavy makeup"
"Male with pointy nose, short brown hair, and slight smile, looks attractive"
```

### API Usage (Python)
```python
import requests

url = "http://127.0.0.1:5000/generate-face/"
data = {"prompt": "Young woman with brown hair and red lipstick"}

response = requests.post(url, json=data)
if response.status_code == 200:
    with open("generated_face.png", "wb") as f:
        f.write(response.content)
```

### API Usage (JavaScript)
```javascript
const generateFace = async (prompt) => {
  const response = await fetch('http://127.0.0.1:5000/generate-face/', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ prompt }),
  });
  const blob = await response.blob();
  return URL.createObjectURL(blob);
};
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- **CelebA Dataset** - Training data for face generation
- **PyTorch Team** - Deep learning framework
- **Hugging Face** - Sentence Transformers library

## 📧 Contact

Parteek - [@iparteek](https://github.com/iparteek)

Project Link: [https://github.com/iparteek/Text-to-Face_Generator](https://github.com/iparteek/Text-to-Face_Generator)

---

⭐ **Star this repo if you find it helpful!** ⭐

