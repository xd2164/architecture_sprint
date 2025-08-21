# Tutor CoPilot: Real-Time Expert Guidance for Tutors

A standalone implementation of Tutor CoPilot based on the research paper "Tutor CoPilot: A Human-AI Approach for Scaling Real-Time Expertise" by Rose E. Wang et al.

## 🎯 What is Tutor CoPilot?

Tutor CoPilot is a Human-AI system that provides real-time expert guidance to tutors during tutoring sessions. It helps tutors:

- **Provide better pedagogical strategies** in real-time
- **Adapt to student needs** and progress
- **Track effectiveness** of different approaches
- **Improve student outcomes** through expert guidance

## 🚀 Quick Start

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Set Environment Variables (Optional)
```bash
# For OpenAI integration
export OPENAI_API_KEY="your_openai_key"

# For Anthropic integration  
export ANTHROPIC_API_KEY="your_anthropic_key"
```

### 3. Run the Application
```bash
# Start the backend
python -m uvicorn main:app --reload --port 8000

# Start the frontend (in another terminal)
cd frontend && npm run dev
```

### 4. Access the Interface
Open your browser and go to: **http://localhost:3000**

## 🏗️ Architecture

### Backend (FastAPI)
- **Real-time suggestion engine**
- **Pedagogical strategy management**
- **Student state tracking**
- **Session analytics**

### Frontend (React + TypeScript)
- **Modern, intuitive interface**
- **Real-time suggestions panel**
- **Conversation history**
- **Session management**

## 📊 Key Features

✅ **Real-time Expert Guidance**
✅ **5 Pedagogical Strategies** (guiding questions, scaffolding, mistake detection, encouragement, concept explanation)
✅ **Student State Tracking** (confused, stuck, making progress, etc.)
✅ **Session Analytics** and effectiveness tracking
✅ **Modern Web Interface**

## 🧠 Pedagogical Strategies

1. **Guiding Questions**: Ask questions that guide student thinking
2. **Scaffolding**: Break complex problems into manageable steps
3. **Mistake Detection**: Identify and address misconceptions
4. **Encouragement**: Provide positive reinforcement
5. **Concept Explanation**: Explain underlying principles

## 📚 Research Foundation

Based on the research paper:
- **Title**: "Tutor CoPilot: A Human-AI Approach for Scaling Real-Time Expertise"
- **Authors**: Rose E. Wang, Ana T. Ribeiro, Carly D. Robinson, Susanna Loeb, Dora Demszky
- **Key Findings**: 4 percentage points higher mastery, 9 percentage points improvement for lower-rated tutors

## 🎮 Demo

Run the demo script to see Tutor CoPilot in action:
```bash
python demo.py
```

## 📁 Project Structure

```
tutor-copilot-standalone/
├── main.py                 # FastAPI application
├── tutor_copilot.py        # Core Tutor CoPilot logic
├── schemas.py              # Pydantic models
├── demo.py                 # Demo script
├── requirements.txt        # Python dependencies
├── frontend/               # React frontend
│   ├── src/
│   ├── package.json
│   └── vite.config.ts
└── README.md
```

## 🔧 API Endpoints

- `POST /sessions` - Start a new session
- `POST /sessions/{id}/suggestions` - Get real-time suggestions
- `POST /sessions/{id}/record-turn` - Record conversation turn
- `POST /sessions/{id}/end` - End session and get summary
- `GET /strategies` - Get available strategies
- `GET /patterns` - Get expert patterns

## 🎯 Usage Example

1. **Start a session** with student and problem context
2. **Enter student messages** and get real-time suggestions
3. **Record conversation turns** to track progress
4. **Review session analytics** and effectiveness

## 📄 License

This implementation is based on research from Stanford University and follows the Apache 2.0 license.

## 📖 Citation

```bibtex
@article{wang2024tutor,
  title={Tutor CoPilot: A Human-AI Approach for Scaling Real-Time Expertise},
  author={Wang, Rose E and Ribeiro, Ana T and Robinson, Carly D and Loeb, Susanna and Demszky, Dora},
  journal={arXiv preprint arXiv:2410.03017},
  year={2024}
}
```
