# Tutor CoPilot: Real-Time Expert Guidance for Tutors

## Overview

Tutor CoPilot is a Human-AI system that provides real-time expert guidance to tutors during tutoring sessions. Based on the research paper ["Tutor CoPilot: A Human-AI Approach for Scaling Real-Time Expertise"](https://github.com/rosewang2008/tutor-copilot), this implementation provides expert-like guidance to help tutors improve their pedagogical effectiveness.

## Key Features

### 🎯 Real-Time Expert Guidance
- Provides instant suggestions based on student responses
- Adapts to student needs and progress in real-time
- Tracks pedagogical strategy effectiveness

### 🧠 Expert Knowledge Base
- Models expert tutoring patterns and strategies
- Includes Socratic questioning, scaffolding, mistake detection, and encouragement
- Personalized recommendations based on student context

### 📊 Session Analytics
- Tracks conversation turns and strategy usage
- Measures effectiveness of different pedagogical approaches
- Provides session summaries and insights

### 🎨 Modern Web Interface
- Intuitive React-based user interface
- Real-time suggestions panel
- Conversation history tracking
- Student and problem context setup

## Architecture

### Backend Components

#### 1. Tutor CoPilot Core (`models/tutor_copilot.py`)
```python
class TutorCoPilot:
    - start_session(): Initialize new tutoring session
    - get_suggestions(): Get real-time guidance
    - record_turn(): Track conversation turns
    - end_session(): Generate session summary
```

#### 2. Pedagogical Strategies
- **Guiding Questions**: Ask questions that guide student thinking
- **Scaffolding**: Break complex problems into manageable steps
- **Mistake Detection**: Identify and address misconceptions
- **Encouragement**: Provide positive reinforcement
- **Concept Explanation**: Explain underlying principles

#### 3. Student State Tracking
- **Engaged**: Student is actively participating
- **Confused**: Student needs clarification
- **Stuck**: Student needs step-by-step guidance
- **Making Progress**: Student is moving toward solution
- **Frustrated**: Student needs encouragement
- **Confident**: Student is ready for challenges

### Frontend Components

#### 1. Session Setup
- Student context configuration (grade level, math level, learning style)
- Problem context setup (problem text, type, difficulty)
- Initial strategy recommendations

#### 2. Real-Time Interface
- Conversation area with student and tutor messages
- Suggestions panel with strategy recommendations
- Session controls and status tracking

#### 3. Analytics Dashboard
- Strategy effectiveness tracking
- Session summaries
- Performance metrics

## API Endpoints

### Session Management
```http
POST /api/copilot/sessions
POST /api/copilot/sessions/{session_id}/suggestions
POST /api/copilot/sessions/{session_id}/record-turn
POST /api/copilot/sessions/{session_id}/end
GET /api/copilot/sessions/{session_id}/status
```

### Analysis and Insights
```http
GET /api/copilot/strategies
GET /api/copilot/expert-patterns
POST /api/copilot/analyze-student-response
```

## Usage Guide

### 1. Starting a Session

1. Navigate to the Tutor CoPilot page
2. Configure student context:
   - Grade level and math proficiency
   - Learning style and confidence level
   - Current emotional state
3. Set up problem context:
   - Problem text and type
   - Difficulty level and learning objectives
   - Common misconceptions to watch for
4. Click "Start Tutor CoPilot Session"

### 2. During the Session

1. **Enter Student Messages**: Type what the student said
2. **Get Suggestions**: Click "Get Suggestions" for real-time guidance
3. **Review Recommendations**: 
   - Strategy type (guiding question, scaffolding, etc.)
   - Urgency level (high, medium, low)
   - Confidence score and reasoning
   - Alternative suggestions
4. **Record Turns**: Save conversation turns for analysis
5. **Adapt Strategy**: Use suggestions to improve your tutoring approach

### 3. Session Analytics

After ending a session, you'll receive:
- Total conversation turns
- Strategies used and their effectiveness
- Student state progression
- Session duration and summary

## Pedagogical Strategies

### Guiding Questions
**Best for**: Concept exploration, problem solving, critical thinking
**Examples**:
- "What patterns do you notice?"
- "How could you check if your answer makes sense?"
- "What would be a good first step here?"

### Scaffolding
**Best for**: Complex problems, new concepts, struggling students
**Examples**:
- "Let's start by identifying what we know"
- "Now let's think about what we need to find"
- "What operation should we use first?"

### Mistake Detection
**Best for**: Addressing misconceptions, error correction
**Examples**:
- "I see what you're thinking, but let's consider..."
- "That's a common mistake. Here's why..."
- "Let's think about this step by step"

### Encouragement
**Best for**: Building confidence, maintaining engagement
**Examples**:
- "Excellent work! You're really thinking this through"
- "That's a great approach! Let's see where it leads"
- "I can see you're making progress"

## Research Foundation

This implementation is based on the research paper:
- **Title**: "Tutor CoPilot: A Human-AI Approach for Scaling Real-Time Expertise"
- **Authors**: Rose E. Wang, Ana T. Ribeiro, Carly D. Robinson, Susanna Loeb, Dora Demszky
- **Key Findings**: 
  - Students with Tutor CoPilot access showed 4 percentage points higher mastery
  - Lower-rated tutors experienced 9 percentage points improvement
  - Cost-effective at $20 per tutor annually
  - Increased use of high-quality pedagogical strategies

## Technical Implementation

### Dependencies
```python
# Backend
openai>=1.0.0
anthropic>=0.7.0
fastapi>=0.100.0
sqlalchemy>=2.0.0
pydantic>=2.0.0

# Frontend
react>=18.0.0
typescript>=5.0.0
tailwindcss>=3.0.0
lucide-react>=0.263.0
```

### Configuration
```python
# Environment variables
OPENAI_API_KEY=your_openai_key
ANTHROPIC_API_KEY=your_anthropic_key
MODEL_PROVIDER=openai  # or anthropic
MODEL_NAME=gpt-4  # or claude-3-sonnet
```

## Getting Started

### 1. Install Dependencies
```bash
# Backend
pip install -r requirements.txt

# Frontend
cd frontend
npm install
```

### 2. Configure Environment
```bash
cp .env.example .env
# Edit .env with your API keys
```

### 3. Start the Application
```bash
# Backend
python -m uvicorn api.main:app --reload

# Frontend
cd frontend
npm run dev
```

### 4. Access Tutor CoPilot
Navigate to `http://localhost:3000/tutor-copilot`

## Contributing

### Adding New Strategies
1. Extend the `PedagogicalStrategy` enum
2. Add strategy information to `_load_pedagogical_strategies()`
3. Update suggestion generation logic
4. Add frontend support for new strategy types

### Improving Student Analysis
1. Enhance `_analyze_current_situation()` method
2. Add more sophisticated NLP for student response analysis
3. Implement machine learning models for better predictions
4. Add support for multimodal inputs (images, audio)

### Extending the Interface
1. Add real-time collaboration features
2. Implement voice input/output
3. Add support for mathematical notation
4. Create mobile-responsive design

## License

This implementation is based on research from Stanford University and follows the Apache 2.0 license as specified in the original repository.

## Citation

If you use this implementation in your research, please cite:

```bibtex
@article{wang2024tutor,
  title={Tutor CoPilot: A Human-AI Approach for Scaling Real-Time Expertise},
  author={Wang, Rose E and Ribeiro, Ana T and Robinson, Carly D and Loeb, Susanna and Demszky, Dora},
  journal={arXiv preprint arXiv:2410.03017},
  year={2024}
}
```

## Support

For questions, issues, or contributions:
1. Check the original research repository: https://github.com/rosewang2008/tutor-copilot
2. Review the research paper: https://arxiv.org/pdf/2410.03017
3. Open an issue in this repository for implementation-specific questions

---

**Note**: This implementation is a research prototype and should be used for educational and research purposes. For production use, additional testing, security measures, and compliance considerations should be implemented.

