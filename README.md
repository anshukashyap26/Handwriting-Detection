# ✍️ Handwriting Detection System  
**Digitizing handwritten text using Deep Learning**

This project automatically converts handwritten text into editable digital text by detecting words in scanned handwritten documents and applying a neural text recognition model.

The system uses a **CNN + Bi-LSTM** architecture for sequential character recognition and a **scale-space technique** for word segmentation, achieving about **90–93% detection and recognition accuracy**. :contentReference[oaicite:1]{index=1}

---

## ⭐ Key Features
- Detects handwritten words using image processing techniques
- Recognizes text using a **Convolutional + Bidirectional LSTM** deep network
- Converts extracted text into editable digital format (PDF/text output)
- Supports paragraph-level handwriting conversion
- Designed for college notes, documents, and scanned text images

---

## 🧠 System Architecture

| Stage | Description |
|------|-------------|
| Preprocessing | Noise removal, grayscale conversion, thresholding |
| Word Detection | **Scale-space technique** identifies word regions in the document |
| Feature Extraction | CNN learns spatial features of handwriting |
| Sequence Modeling | Bi-LSTM interprets character sequences |
| Output Generation | Continuous text stored as a readable, editable document |

---

## 📂 Repository Structure
Handwriting-Detection/
│
├── src/ # core recognition + segmentation logic
├── models/ # saved model weights
├── data/ # sample handwritten data
├── outputs/ # recognized text results
│
├── README.md
├── requirements.txt
└── .gitignore

yaml
Copy code

---

## ⚙️ Installation

```bash
pip install -r requirements.txt
📥 Input Format
Provide a scanned handwritten image or a handwritten notes photo:

bash
Copy code
data/sample.jpg
🚀 Run Detection
bash
Copy code
python -m src.detect --image data/sample.jpg
Output example:

mathematica
Copy code
Input Image: Handwritten notes
Output Text: "Deep learning enables automated handwriting recognition..."
Final output will be saved under:

bash
Copy code
outputs/result.txt
