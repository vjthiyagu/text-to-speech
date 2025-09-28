# 🎙️ Speech-to-Text Transcript Project

This project converts **speech audio files into text transcripts** using Python and Google Colab.  
It leverages **SpeechRecognition** and **pydub** libraries to process `.wav` / `.mp3` audio files.  

## 🚀 Features
- Upload audio files (MP3/WAV)
- Convert speech to text using Google Speech API (via `speechrecognition`)
- Export transcripts as `.txt` files
- Works directly in **Google Colab**

## 📂 Project Structure
```
speech-to-text-transcript/
│── README.md
│── requirements.txt
│── main.ipynb   # Google Colab notebook
│── app.py       # Standalone Python script
│── data/        # Audio files
│── output/      # Transcripts
```

## ⚙️ Installation
Clone the repository:
```bash
git clone https://github.com/your-username/speech-to-text-transcript.git
cd speech-to-text-transcript
```

Install dependencies:
```bash
pip install -r requirements.txt
```

## ▶️ Run in Google Colab
1. Open **Google Colab**
2. Upload `main.ipynb`
3. Upload your audio files into `data/` folder
4. Run all cells to generate transcripts

## ▶️ Run Locally
```bash
python app.py
```

## 📦 Requirements
- Python 3.x
- SpeechRecognition
- pydub

Install via:
```bash
pip install SpeechRecognition pydub
```

## 📝 Example
Input Audio: `sample_audio.wav`  
Output Transcript:
```
Hello everyone, welcome to my project on speech-to-text transcription.
```

## 📌 License
MIT License
