# Poetic Personality Chatbot 🌙✨

**Author:** Kartavya Gupta  
**Email:** kartavyagupta2906@gmail.com  

---

## 📖 Introduction

The **Poetic Personality Chatbot** is a creative conversational AI designed to transform ordinary user input into emotionally rich, poetic responses. Powered by **Google’s Gemini Large Language Model (LLM)**, this chatbot behaves like a soulful poetic companion. Whether the user expresses happiness, sadness, confusion, or introspection, the chatbot listens and replies in the form of expressive verses filled with metaphor and rhythm.

The core aim of this project is to go beyond standard question–answer chatbots and explore how **prompt engineering** and **multimodal interaction** (text + voice) can make AI more artistic, immersive, and emotionally engaging.

---

## 🎯 Features

- 📝 Emotion-aware poetic responses  
- 🎭 Adaptive poetic tone based on user input  
- ⌨️ Typing animation for real-time poet effect  
- 🔊 Text-to-speech recitation using gTTS  
- 📚 Poem archiving to a downloadable diary file  
- ☁️ Runs entirely on Google Colab  

---

## 🛠️ Tech Stack

- **Platform:** Google Colab  
- **LLM:** Google Gemini (Gemini 2.0 Flash)  
- **Language:** Python  
- **Libraries Used:**
  - `google-genai`
  - `gTTS`
  - `IPython.display`
  - `time`

---

## ⚙️ Setup & Implementation Steps

### 1. Environment Setup
- Google Colab is used for seamless API integration and browser-based execution.
- Required libraries are installed directly in the Colab notebook.

### 2. API Integration
- Gemini API key is securely accessed using `userdata.get()` in Colab.
- A Gemini client is initialized using `genai.Client()`.
- A conversational session is created with the Gemini 2.0 Flash model.

### 3. Poem Generation
- A custom `ask()` function sends user input to Gemini with a prompt that enforces a poetic personality.
- The chatbot dynamically adjusts poem length and tone based on emotional intensity.

### 4. Typing Animation & Voice Playback
- The `flow()` function displays the poem character-by-character, simulating live poetic composition.
- The `recite()` function converts the poem into speech using Google Text-to-Speech (gTTS) and plays it inline.

### 5. Poem Archiving
- Users are asked whether they want to save the generated poem.
- If confirmed, the poem is appended to `diary.txt` and downloaded automatically.

---

## 🚧 Challenges Faced

### 🎙️ Audio Input Limitations
Google Colab does not support real-time microphone input. While speech-to-text was explored using `speech_recognition`, it required external audio files, breaking conversational flow.

### 🖼️ Image Generation Constraints
Attempts to generate poetic imagery using DALL·E were limited due to content constraints and prompt interpretation issues.

### 🧠 Prompt Engineering
Fine-tuning prompts to ensure *original poetic responses* (instead of paraphrasing user input) required multiple iterations.

### 🔊 Audio Synchronization
Careful timing using `time.sleep()` was needed to prevent overlap between animated text output and voice playback.

---

## ✅ Conclusion

The **Poetic Personality Chatbot** demonstrates how large language models can be guided to express creativity and emotion through thoughtful prompt engineering. By blending poetic language, animated text, and voice narration, the chatbot offers an experience that feels more like conversing with a reflective poet than interacting with a machine.

Despite platform limitations, the project successfully delivers an emotionally engaging AI system that highlights the artistic potential of modern LLMs.

---

## 🌱 Reflection & Learnings

This project emphasized the power of **prompt design** in shaping AI behavior. Minor changes in wording significantly altered the emotional depth and creativity of responses. I learned how system prompts define personality, tone, and style in LLM-based applications.

Integrating text-to-speech brought responses to life and enhanced user engagement. While Colab limited real-time speech input, it encouraged creative problem-solving within constraints. Overall, this project deepened my understanding of:
- LLM APIs  
- Prompt engineering  
- Multimodal AI interaction  

It reinforced the idea that AI doesn’t just have to *inform*—it can also *inspire, express, and connect*.

---

## 👤 Author

**Kartavya Gupta**  
📧 kartavyagupta2906@gmail.com  
