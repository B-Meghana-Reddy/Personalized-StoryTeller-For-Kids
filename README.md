# 📚 Personalized Storyteller for Kids

An AI-powered web application that generates **personalized children's stories** based on user input. The app supports **bedtime**, **educational**, and **emotion-based stories**, auto-generates **story illustrations**, provides **voice narration** in English, Hindi, and Telugu, and ensures a fun, interactive reading experience.

## 🚀 Features

- 🧒 **Personalized Stories**: Input child’s name, age, gender, interests, emotions, and choose story type (Bedtime, Educational).
- 🌐 **Multi-language Support**: Generate stories in English, Hindi, or Telugu using AI translation.
- 🖼️ **Story Illustrations**: Each story comes with auto-generated AI-based images.
- 🔈 **Voice Narration**: Listen to stories in various voices and languages using Text-to-Speech.
- 🎭 **Emotion-Based Personalization**: Happy, sad, excited, or scared? The story adapts to the child’s emotion.
- 👨‍👩‍👧‍👦 **Login & History**: User authentication and personalized story history.

---

## 🧠 Tech Stack

| Layer          | Technology                                                                 |
|----------------|----------------------------------------------------------------------------|
| Frontend       | HTML, CSS, Bootstrap                                                       |
| Backend        | Django (Python)                                                            |
| AI API         | Gemini API (Google) for story generation                                   |
| Translation    | IndicTrans2 Models (via Hugging Face Transformers)                        |
| Image Gen      | Stability AI (`prompthero/openjourney`) via Hugging Face API              |
| TTS (Audio)    | Google Text-to-Speech (gTTS for multi-language narration)                  |
| Database       | SQLite (can be upgraded to PostgreSQL or MySQL)                           |
| Hosting        | (Optional) Render / Railway / Heroku                                       |

---

## 📝 How It Works

1. **User Registration/Login**
2. **Story Form Submission**:
   - Inputs: Name, Age, Gender, Interests, Emotion, Language, Story Type, Voice Type
3. **Story Generation**:
   - Gemini API generates a simple, engaging children's story
   - Story is tailored to age, emotion, and preferences
4. **Translation (if needed)**:
   - Translates story to Hindi or Telugu using IndicTrans2
5. **Illustration Generation**:
   - Prompts are extracted to generate matching story images
6. **Narration**:
   - Story is read aloud with selected voice and language
7. **Display**:
   - Final story page with illustrations, play button for narration, and download option

---

