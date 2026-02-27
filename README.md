# 🤖 AI Task Manager & Planner
## **Intelligent Agentic Edition** ⚡

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.29+-red.svg)](https://streamlit.io/)
[![Google Gemini](https://img.shields.io/badge/Gemini-AI-orange.svg)](https://ai.google.dev/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-CNN-FF6F00.svg)](https://www.tensorflow.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> **Manage your tasks, goals, and projects with AI-powered planning and emotional intelligence.** Features intelligent agentic AI, CNN-based distraction detection, beautiful analytics, and zero configuration hassle.

---

## 🌟 Why Choose AI Task Manager

### 🎯 **What Makes It Powerful**

| Feature | Basic Tools | **AI Task Manager** |
|---------|-------------|-------------------|
| Task Understanding | Manual input | ✅ **AI parses ANY goal** - vague or detailed |
| Plan Creation | Templates | ✅ **Personalized AI plans** with structure |
| Progress Tracking | Basic checkboxes | ✅ **Advanced analytics + streaks + insights** |
| Distraction Detection | Manual focus | ✅ **CNN-based emotion/distraction detection** |
| User Experience | Plain forms | ✅ **Beautiful modern UI with animations** |
| Insights | Basic stats | ✅ **AI-powered recommendations** |
| Error Handling | Crashes easily | ✅ **Intelligent error recovery** |

### ⚡ **Core Superpowers**

🤖 **Intelligent AI Agents**
- 🎯 **Goal Agent**: Understands and structures complex goals into actionable tasks
- 📅 **Planner Agent**: Creates adaptive day-by-day plans with optimal pacing
- ✅ **Task Manager**: Tracks progress, manages dependencies, and adapts dynamically
- 📊 **Report Agent**: Generates insights, trends, and actionable recommendations

🧠 **Advanced Computer Vision**
- 🎭 **Emotion Detection**: CNN model detects emotional state from video/images (fer2013 trained)
- 👁️ **Distraction Detection**: Identifies focus levels and suggests breaks
- 📊 **Visual Analytics**: Real-time emotion trend analysis

💎 **Production-Grade Quality**
- ✨ **Beautiful Modern UI** with Streamlit and custom CSS
- 📊 **Advanced Analytics** with charts, heatmaps, and progress gauges
- 📱 **Responsive Design** works on any device
- 💾 **Persistent Storage** with auto-save functionality
- 🚀 **Optimized Performance** with intelligent caching

---

## 🚀 Quick Start (5 Minutes)

### Prerequisites
- Python 3.8+
- Google Gemini API key (free)
- 200MB disk space for CNN model

### Option 1: Quick Setup

```bash
# Clone or download the repository
cd "Ai tAsk Manager"

# Create virtual environment
python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Configure your API key
# Edit .env and add your GEMINI_API_KEY

# Launch the app
streamlit run ui/app.py
```

### 🔑 Get Your Free Gemini API Key

1. Visit: [https://aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
2. Sign in with your Google account
3. Click "Create API Key"
4. Copy your key and add to `.env` file:
   ```
   GEMINI_API_KEY=your_api_key_here
   ```

**That's it!** Your AI Task Manager is ready! 🎉

---

## 💡 Features & Capabilities

### 🎯 1. Intelligent Goal & Task Parsing

**Understand complex goals instantly:**

```
User: "learn web development"
AI: Generates structured 60-day roadmap with milestones

User: "prepare for AWS certification exam" 
AI: Creates focused 90-day study plan with practice tests

User: "improve problem-solving skills"
AI: Develops progressive 45-day learning path
```

### 📅 2. Smart Adaptive Planning

- **AI-Powered Scheduling**: Automatically creates day-by-day tasks
- **Learning Science**: Applies spaced repetition and progressive difficulty
- **Dynamic Adaptation**: Adjusts based on your progress and feedback
- **Resource Integration**: Recommends learning materials and tools
- **Milestone Tracking**: Celebrates progress with visual checkpoints

### 🧠 3. Computer Vision & Emotion Detection

- **Real-time Emotion Recognition**: Monitors focus and engagement using CNN
- **Distraction Alerts**: Detects when you need breaks or support
- **Emotion Trends**: Track emotional patterns during learning
- **Adaptive Suggestions**: AI recommends adjustments based on emotion data

Model Details:
- Framework: TensorFlow/Keras (CNN architecture)
- Dataset: FER2013 (7 emotion classes)
- Detector: Real-time face emotion detection
- Emotions tracked: Angry, Disgust, Fear, Happy, Neutral, Sad, Surprise

### 📊 4. Advanced Analytics Dashboard

**Track your progress with beautiful visualizations:**

- 📈 **Progress Gauges**: Visual milestones and completion percentage
- 🗓️ **Activity Heatmap**: Daily learning patterns and consistency
- 🔥 **Streak Counter**: Current and best streak tracking
- 📊 **Topic Distribution**: See where you're spending time
- 🎯 **Pace Analysis**: On track / Ahead / Needs boost indicators
- 📈 **Cumulative Progress**: Long-term trend analysis

### 🏆 5. Gamification & Motivation

**Stay motivated with achievements and rewards:**

**Achievement Types:**
- 🌟 First Task Completed
- 🔥 7-Day Streak
- 💪 30-Day Commitment  
- 🎯 25% Complete
- ⭐ 50% Milestone
- 🏆 100% Master

**Engagement Features:**
- Progress visualization with animations
- Streak protection notifications
- Daily motivation messages
- Achievement unlocks
- Performance badges

### 📱 6. Beautiful, Responsive UI

- ✨ **Modern Design**: Gradient backgrounds and smooth animations
- 📊 **Interactive Charts**: Plotly-based visualizations
- 🎨 **Color-Coded Status**: Quick visual scanning
- 📱 **Mobile Friendly**: Responsive layout for any device
- ⚡ **Real-time Updates**: Instant feedback on changes
- 💾 **Persistent State**: Auto-save all your progress

---

---

## 🛠️ Technology Stack

### Core Technologies

```
Frontend:         Streamlit (Python-based web framework)
AI LLM:           Google Gemini 2.0 Flash
Computer Vision:  TensorFlow/Keras CNN
Data Storage:     JSON-based persistent memory
Visualizations:   Plotly
Styling:          Custom CSS3 with Streamlit theming
```

### Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│           User Input (Goals, Tasks, Feedback)           │
└────────────────┬────────────────────────────────────────┘
                 │
        ┌────────▼────────────────────┐
        │   🎯 Goal Parsing Agent      │  ← Analyzes & structures
        └────────┬─────────────────────┘
                 │
        ┌────────▼────────────────────┐
        │   📅 Planner Agent           │  ← Creates adaptive plan
        └────────┬─────────────────────┘
                 │
        ┌────────▼────────────────────┐
        │   💾 Memory Manager          │  ← Persistent JSON storage
        └────────┬─────────────────────┘
                 │
    ┌────────────┴──────────────┬─────────────────┐
    │                           │                 │
    ▼                           ▼                 ▼
┌──────────────┐        ┌──────────────┐   ┌──────────────┐
│ ✅ Task      │        │ 📊 Report    │   │ 🧠 CNN Model │
│ Manager      │        │ Agent        │   │ (Emotion)    │
└──────────────┘        └──────────────┘   └──────────────┘
    │                           │                 │
    └────────────┬──────────────┴─────────────────┘
                 │
        ┌────────▼────────────────────┐
        │   📱 Streamlit UI            │
        │   (Dashboard & Interactions) │
        └──────────────────────────────┘
```

### Project Dependencies

Core libraries:
- `google-generativeai` - Gemini AI integration
- `streamlit` - Web UI framework
- `tensorflow` / `keras` - CNN model and prediction
- `opencv-python` - Image processing
- `pillow` - Image handling
- `numpy` / `pandas` - Data processing
- `plotly` - Interactive visualizations

See `requirements.txt` for complete list with versions.

---

## 📂 Project Structure

```
Ai tAsk Manager/
│
├── 📱 ui/
│   ├── app.py              # Main Streamlit interface
│   └── app_pages.py        # Custom page components
│
├── 🤖 agents/
│   ├── goal_agent.py       # Goal parsing & understanding
│   ├── planner_agent.py    # Schedule creation  
│   ├── task_manager.py     # Task tracking & management
│   ├── report_agent.py     # Insight generation
│   └── __init__.py
│
├── 🧠 cnn/
│   ├── cnn_model.py        # CNN emotion detection model
│   ├── cnn_page.py         # Emotion detection UI page
│   ├── model/
│   │   └── distraction_cnn.keras  # Trained model weights
│   ├── data/
│   │   ├── fer2013.csv     # Training dataset
│   │   ├── train/          # Training images (7 emotions)
│   │   └── test/           # Test images (7 emotions)
│   └── __init__.py
│
├── 💾 memory/
│   ├── memory_manager.py   # JSON data persistence
│   ├── memory.json         # Data storage file
│   └── __pycache__/
│
├── 🛠️ utils/
│   ├── constants.py        # App constants
│   ├── prompts.py          # AI prompt templates
│   ├── validator.py        # Input validation
│   ├── logger.py           # Logging utilities
│   ├── error_handler.py    # Error handling
│   ├── export_utils.py     # Export functionality
│   └── __init__.py
│
├── ⚙️ Configuration
│   ├── .env                # Environment variables (create this)
│   ├── .env.example        # Example configuration
│   ├── .gitignore          # Git ignore rules
│   ├── config.py           # Application configuration
│   └── requirements.txt    # Python dependencies
│
├── 📄 Documentation
│   ├── README.md           # This file
│   └── check_models.py     # Model validation utility
│
└── 🚀 Entry Points
    └── main.py             # CLI interface
```

---

## 🎯 Use Cases

### 🎓 **Students & Learners**
- Create structured learning plans from vague goals
- Track study progress with AI insights
- Get motivated with gamification and achievements
- Monitor emotional state during learning sessions

### 💼 **Professionals & Career Growth**
- Plan skill development strategically
- Prepare for certifications (AWS, Azure, Google Cloud, etc.)
- Track professional learning objectives
- Balance work and learning with adaptive scheduling

### 👨‍💻 **Developers & Engineers**
- Master new programming languages
- Prepare for technical interviews
- Plan system design deep dives
- Build project portfolios systematically

### 🏢 **Organizations & Teams**
- Manage employee learning initiatives
- Track team skill development
- Create company-wide learning paths
- Measure learning impact on productivity

### 🧠 **Wellness & Focus**
- Understand emotional patterns during work
- Identify and manage distractions
- Take data-driven breaks
- Improve focus and productivity

---

## ⚙️ Configuration & Customization

### 🔧 Basic Configuration

Edit `config.py` to customize application defaults:

```python
# Default task/plan duration
DEFAULT_PLAN_DURATION_DAYS = 30
DEFAULT_HOURS_PER_DAY = 2.0

# AI Model settings
GEMINI_MODEL = "gemini-2.0-flash"
TEMPERATURE = 0.7

# CNN Model settings
CNN_MODEL_PATH = "cnn/model/distraction_cnn.keras"
EMOTION_DETECTION_ENABLED = True
```

### 🤖 Customize AI Behavior

Edit `utils/prompts.py` to adjust how agents generate plans:

```python
GOAL_PARSING_PROMPT = """
[Customize the goal parsing instruction...]
Adjust creativity, structure, and focus...
"""

PLANNING_PROMPT = """
[Customize the planning instruction...]
Adjust difficulty progression, pacing, duration...
"""
```

### 🧠 Fine-tune Emotion Detection

The CNN model can be retrained with custom emotion data:

```bash
# Prepare your emotion images in cnn/data/train/[emotion]/
# Update paths in cnn/cnn_model.py
# Run training script
python cnn/cnn_model.py --train
```

### 💾 Data Persistence

Configure memory/data storage:

```python
# In memory/memory_manager.py
STORAGE_PATH = "memory/memory.json"
AUTO_SAVE_INTERVAL = 30  # seconds
BACKUP_ENABLED = True
```

---

## 📊 Performance & Limits

| Metric | Value |
|--------|-------|
| Max Plan Duration | 365 days |
| Max Daily Hours | 12 hours |
| Max Topics per Plan | 20 topics |
| API Response Time | 3-10 seconds |
| Concurrent Users | Unlimited (local) |
| Storage | JSON (upgradeable to DB) |

---

## 🤝 Contributing

We love contributions! Here's how you can help:

### 🐛 **Report Bugs**
Open an [issue](https://github.com/yourusername/study-planner/issues) with:
- Clear description
- Steps to reproduce
- Expected vs actual behavior
- Screenshots if applicable

### ✨ **Suggest Features**
Create a [feature request](https://github.com/yourusername/study-planner/issues/new?template=feature_request.md) with:
- Use case description
- Proposed solution
- Alternative solutions considered

### 💻 **Submit Pull Requests**

1. Fork the repository
2. Create feature branch: `git checkout -b feature/AmazingFeature`
3. Commit changes: `git commit -m 'Add AmazingFeature'`
4. Push to branch: `git push origin feature/AmazingFeature`
5. Open Pull Request

### 📝 **Improve Documentation**
- Fix typos
- Add examples
- Clarify instructions
- Translate to other languages

---

## 🗺️ Roadmap

### 🚧 **Planned Features** (v2.0)

- [ ] 🌙 **Dark Mode** - Eye-friendly theme option
- [ ] 📱 **Mobile App** - Native iOS/Android apps
- [ ] 🔗 **Calendar Integration** - Google Calendar, Outlook sync
- [ ] 👥 **Multi-User Support** - Team collaboration features
- [ ] 🔔 **Smart Notifications** - Email & push reminders
- [ ] 🗄️ **Database Backend** - PostgreSQL/MongoDB support
- [ ] 📊 **Advanced Emotion Analytics** - Detailed mood trends
- [ ] 🎮 **Leaderboards** - Social competition features
- [ ] 🌐 **Multi-Language** - i18n internationalization
- [ ] 📚 **Resource Recommendations** - Curated learning materials
- [ ] 📝 **AI Tutoring** - Interactive Q&A chatbot
- [ ] 🎤 **Voice Commands** - Hands-free task management

### 💡 **Future Enhancements** (v3.0+)

- Real-time video emotion tracking from webcam
- Spaced repetition system integration
- Pomodoro timer with emotion breaks
- Study buddy matching system
- AI-generated quiz generation
- Virtual study groups
- Blockchain-verified certificates
- VR/AR immersive learning
- Integration with LMS platforms (Coursera, Udemy, etc.)

---

## ❓ Frequently Asked Questions

<details>
<summary><b>Q: Is this completely free?</b></summary>
<br>
Yes! The application is free and open-source. You only need a free Google Gemini API key, which includes a generous free tier for personal use.
</details>

<details>
<summary><b>Q: Do I need ML/AI experience to use this?</b></summary>
<br>
No! Everything is pre-configured. Just follow the quick start guide and you're ready to go. The CNN model is already trained and included.
</details>

<details>
<summary><b>Q: What systems does it support?</b></summary>
<br>
Windows, macOS, and Linux. The application runs in your browser via Streamlit.
</details>

<details>
<summary><b>Q: Can I use this offline?</b></summary>
<br>
Partially. Once plans are created, you can view and track them offline. Creating new plans and emotion detection requires internet connection for AI features.
</details>

<details>
<summary><b>Q: How is my data stored and protected?</b></summary>
<br>
All data is stored locally in `memory/memory.json`. Nothing is sent to external servers except API calls to Gemini (your prompts only). You have full control over your data.
</details>

<details>
<summary><b>Q: Can multiple people use the same installation?</b></summary>
<br>
Currently it's single-user. Multi-user support is planned for v2.0. For now, each user should have their own installation.
</details>

<details>
<summary><b>Q: How do I change or restart a plan?</b></summary>
<br>
You can create new plans anytime. All previous plans are saved and accessible in the "All Plans" section. You can view, resume, or start fresh with any plan.
</details>

<details>
<summary><b>Q: What emotion detection capabilities does it have?</b></summary>
<br>
The CNN model detects 7 emotions: Happy, Sad, Angry, Disgust, Fear, Surprise, and Neutral. It requires a webcam or image input for real-time detection.
</details>

<details>
<summary><b>Q: Can I retrain the emotion detection model?</b></summary>
<br>
Yes! See the configuration section for instructions on retraining with your own emotion data.
</details>

<details>
<summary><b>Q: What if I find a bug?</b></summary>
<br>
Please open an issue with details about the problem. Include error messages, steps to reproduce, and your system information.
</details>

---

## 🏆 Success Stories

Share your achievements using this AI Task Manager! We'd love to hear about:

- 🎓 Learning goals you achieved
- 🔥 Your longest streak
- 📈 Progress milestones you reached
- 💡 Features that helped you most

Submit your story via GitHub issues or discussions!

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

**MIT License Summary:**
- ✅ Free to use, modify, and distribute
- ✅ Can be used commercially
- ✅ Can be used privately
- ❌ No warranty provided
- ❌ No liability assumed

---

## 🙏 Acknowledgments

- **Google Gemini AI** - Powering intelligent task planning and insights
- **TensorFlow/Keras** - Deep learning framework for emotion detection
- **Streamlit** - Beautiful and fast web framework
- **Plotly** - Interactive data visualizations
- **FER2013 Dataset** - Training data for emotion recognition model
- **Open Source Community** - Continuous inspiration and support

---

## 📞 Support & Contact

### 💬 **Get Help**

- 📧 **Email**: Submit issues for support inquiries
- 📖 **Documentation**: Check code comments and docstrings
- 🐛 **Bug Reports**: [GitHub Issues](../../issues)
- 💡 **Feature Ideas**: [GitHub Discussions](../../discussions)

### 🤝 **Contributing**

We welcome contributions! Please:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/YourFeature`
3. Commit changes: `git commit -m 'Add YourFeature'`
4. Push to branch: `git push origin feature/YourFeature`
5. Open a Pull Request

---

## 📊 Performance Specifications

| Metric | Value |
|--------|-------|
| Max Plan Duration | 365 days |
| Max Daily Hours | 12 hours |
| Max Tasks per Plan | 1000+ tasks |
| Max Concurrent Emotions | Real-time (webcam) |
| API Response Time | 3-10 seconds |
| Concurrent Users | 1 (current), Unlimited planned |
| Storage | JSON (upgradeable to DB) |
| Min Storage Required | ~500MB (includes model) |

---

## 🚀 Getting Help

### Troubleshooting

**Gemini API not working:**
- Verify API key is correct in `.env`
- Check internet connection
- Ensure API is enabled in Google Cloud Console

**CNN Model not loading:**
- Verify `cnn/model/distraction_cnn.keras` exists
- Check TensorFlow installation: `pip install tensorflow`
- Run `python check_models.py` to validate

**Streamlit issues:**
- Clear cache: `streamlit cache clear`
- Restart server and browser
- Check Python version (3.8+ required)

**Data not saving:**
- Verify `memory/` folder exists and is writable
- Check disk space availability
- Ensure `memory/memory.json` isn't corrupted

---

## 💖 Support the Project

Love this project? Here's how you can help:

1. ⭐ **Star** the repository on GitHub
2. 🔀 **Fork** and contribute improvements
3. 📢 **Share** with friends and colleagues
4. 🐛 **Report bugs** to help improve quality
5. 💡 **Suggest features** for future versions
6. 📝 **Write tutorials** or blog posts
7. 🙋 **Help others** in discussions and issues

---

<div align="center">

**Made with ❤️ and 🤖 AI**

**Transform Your Task Management Today! 🚀**

[⬆ Back to Top](#-ai-task-manager--planner)

---

**© 2024 AI Task Manager | Open Source | MIT License**

</div>