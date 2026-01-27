# 💊 X-AID - AI for Multimodal Fake Medicine Detection 🤖

---

## 📌 Overview

X-AID is a multimodal AI system designed to detect counterfeit medicines using computer vision and natural language processing. The system analyzes medicine packaging images along with extracted label text to determine authenticity.

Counterfeit drugs pose a serious public health risk. Traditional detection methods rely on laboratory equipment and are not scalable. X-AID provides a low-cost AI-based alternative using image analysis and text validation.

The system integrates:
- 👁 Visual inspection of packaging  
- 📝 OCR-based text extraction  
- 🧠 NLP/LLM-based validation  
- 🔗 Fusion-based decision making  

---

## ✨ Features

- 🧠 Deep learning-based packaging inspection  
- 📝 Text extraction from medicine labels (OCR)  
- 🔍 NLP/LLM validation of printed information  
- 🔗 Multimodal fusion for improved reliability  
- ⚡ Real-time authenticity prediction  
- 🌐 Web-based interface  
- 📊 Explainable output with confidence score  

---

## 📂 Dataset

- 🖼 Real and simulated counterfeit medicine packaging images  
- 🏷 Annotated using Roboflow  
- 📦 Exported in YOLOv8-compatible format  

### 📊 Data Split
- 📘 70% Training  
- 📗 20% Validation  
- 📕 10% Testing  

Dataset variations include:
- 💡 Lighting differences  
- 📦 Packaging inconsistencies  
- 🎨 Logo distortions  
- 🔤 Text formatting variations  

---

## 🛠 Tech Stack

### 📝 Programming Language
- **Python** — Core development language  

---

### 🤖 Artificial Intelligence & Machine Learning

- **YOLOv8 (Ultralytics)** — Packaging anomaly detection  
- **PyTorch** — Deep learning framework  
- **LLaMA (via Groq API)** — Text authenticity validation  
- **Scikit-learn** — Evaluation metrics & model analysis  

---

### 👁 Computer Vision

- **OpenCV** — Image preprocessing & enhancement  
- **Tesseract OCR** — Text extraction from packaging  

---

### 📊 Data & Dataset Management

- **NumPy** — Numerical computation  
- **Pandas** — Data manipulation  
- **Roboflow** — Dataset annotation & version control  

---

## 🚀 Usage

1. Upload a clear image of the medicine packaging.

<div align="center" style="white-space: nowrap;">
  <img src="https://github.com/user-attachments/assets/30fde00d-d299-42af-8e1e-410892f68681" object-fit:contain; display:inline-block;" />
  </div>

2. The system performs:
   - 👁 Visual analysis  
   - 📝 Text extraction (OCR)  
   - 🧠 Text validation (NLP/LLM)

<div align="center" style="white-space: nowrap;">
  <img src="https://github.com/user-attachments/assets/17aef391-4c59-4a5e-94fa-74ff9196bb8c"style="width:450px; height:400px; object-fit:contain; display:inline-block;" />
  <img src="https://github.com/user-attachments/assets/ccf1e57a-1cf5-485b-95dc-2e79122bf056"style="width:450px; height:400px; object-fit:contain; display:inline-block;" /> 
</div>

  
3. The final result is displayed:
   - ✅ Genuine or ❌ Counterfeit  
   - 📊 Confidence score  
   - 🧾 Explanation of decision

<div align="center" style="white-space: nowrap;">
  <img src="https://github.com/user-attachments/assets/e711dd3e-26b7-4b7b-af34-b6046173744c"style="width:450px; height:300px; object-fit:contain; display:inline-block;" />
  <img src="https://github.com/user-attachments/assets/0e37ace6-85b9-4c16-9523-8a2306e2819b" style="width:450px; height:300px; object-fit:contain; display:inline-block;" />
</div>

For best results:
- Use a well-lit image  
- Ensure packaging text is clearly visible  
- Avoid heavy glare or obstruction  

---

## 🎯 Further Development Goals

- 📈 Expand dataset with real-world counterfeit samples  
- 🔍 Improve recall for genuine medicines  
- 🧠 Replace rule-based fusion with learned fusion model  
- 📱 Optimize for mobile deployment  
- 🔄 Add similarity-based verification using Siamese networks  
- 💡 Improve OCR robustness under glare conditions  
- 🏛 Integrate pharmaceutical regulatory databases  

---

## 📊 Expected Results

- Reliable detection of counterfeit packaging anomalies  
- Improved robustness through multimodal fusion  
- Real-time inference capability  
- Scalable and cost-effective verification system  

---

## 🤝 Contributing

Contributions are welcome.

- 💡 Suggest improvements  
- 📈 Enhance model performance  
- 🔗 Improve fusion strategy  
- ⚙ Optimize deployment  

Please ensure:
- Code is clean and modular  
- API keys are not exposed  
- Clear description of changes is included  

---

## 📚 License

This project is developed for academic and research purposes.
