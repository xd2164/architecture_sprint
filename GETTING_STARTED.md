# Getting Started with SocraticLM-BaaS

This guide will help you get up and running with the SocraticLM-BaaS platform quickly.

## 🚀 Quick Start

### Option 1: Automated Setup (Recommended)

1. **Run the setup script**
   ```bash
   python setup.py
   ```

2. **Start the application**
   ```bash
   ./start.sh
   ```

3. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:8000
   - API Documentation: http://localhost:8000/docs

### Option 2: Manual Setup

#### Prerequisites

- **Python 3.8+**
- **Node.js 16+**
- **Git**

#### Step 1: Backend Setup

1. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Initialize database**
   ```bash
   python -c "from core.database import init_db; init_db()"
   ```

4. **Start backend server**
   ```bash
   cd api
   uvicorn main:app --reload --host 0.0.0.0 --port 8000
   ```

#### Step 2: Frontend Setup

1. **Install dependencies**
   ```bash
   cd frontend
   npm install
   ```

2. **Start development server**
   ```bash
   npm run dev
   ```

## 🧪 Testing Your Setup

Run the test script to verify everything is working:

```bash
python test_setup.py
```

This will test:
- Backend connectivity
- Frontend accessibility
- API endpoints
- Database connection

## 📁 Project Structure

```
SocraticLM-BaaS/
├── api/                    # FastAPI backend
│   └── main.py            # Main application
├── core/                   # Core business logic
│   ├── config.py          # Configuration
│   ├── database.py        # Database setup
│   ├── models.py          # SQLAlchemy models
│   └── schemas.py         # Pydantic schemas
├── frontend/              # React frontend
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── pages/         # Page components
│   │   └── api/           # API client
│   └── package.json
├── evaluation/            # Evaluation engine
├── models/                # ML models
├── SocraticLM/            # SocraticLM framework
├── requirements.txt       # Python dependencies
├── setup.py              # Setup script
├── start.sh              # Start script
└── test_setup.py         # Test script
```

## 🔧 Configuration

### Environment Variables

The application uses a `.env` file for configuration. The setup script creates this automatically, but you can customize it:

```env
# Application
APP_NAME=SocraticLM-BaaS
DEBUG=true
LOG_LEVEL=INFO

# Database
DATABASE_URL=sqlite:///./tutorbench.db

# Security
SECRET_KEY=your-secret-key-here

# API Keys (optional)
OPENAI_API_KEY=
ANTHROPIC_API_KEY=
```

### Database

The application uses SQLite by default for development. For production, you can use PostgreSQL:

```env
DATABASE_URL=postgresql://user:password@localhost/tutorbench
```

## 🎯 Using the Application

### 1. Create a Tutoring Session

1. Navigate to the "Create Session" page
2. Select a student persona (e.g., "struggling_learner")
3. Choose a problem template or create a custom problem
4. Select an AI tutoring model
5. Start the session

### 2. Evaluate Sessions

1. Complete a tutoring session
2. Navigate to session details
3. Select evaluation rubrics
4. Choose evaluation method
5. Review results

### 3. View Analytics

- **Dashboard**: Overview of all sessions
- **Sessions**: Detailed session list
- **Models**: Performance comparison
- **Analytics**: Advanced metrics

## 🐳 Docker Deployment

For production deployment, use Docker:

```bash
# Build and run all services
docker-compose up --build

# Run with production profile
docker-compose -f docker-compose.yml --profile production up --build
```

## 🔍 Troubleshooting

### Common Issues

1. **Backend won't start**
   - Check if port 8000 is available
   - Verify Python dependencies are installed
   - Check the `.env` file configuration

2. **Frontend won't start**
   - Check if port 3000 is available
   - Verify Node.js dependencies are installed
   - Check for TypeScript errors

3. **Database errors**
   - Run database initialization: `python -c "from core.database import init_db; init_db()"`
   - Check database file permissions
   - Verify database URL in `.env`

4. **API connection errors**
   - Ensure backend is running on port 8000
   - Check CORS configuration
   - Verify API endpoints in frontend configuration

### Getting Help

1. **Check logs**
   - Backend logs: Look at the terminal running uvicorn
   - Frontend logs: Check browser console
   - Database logs: Check SQLAlchemy output

2. **Run tests**
   ```bash
   python test_setup.py
   ```

3. **Check documentation**
   - API docs: http://localhost:8000/docs
   - Frontend README: `frontend/README.md`
   - Development guide: `DEVELOPMENT.md`

## 📚 Next Steps

1. **Explore the API**
   - Visit http://localhost:8000/docs
   - Try the interactive API documentation
   - Test different endpoints

2. **Customize the Application**
   - Add new student personas
   - Create custom problem templates
   - Implement new evaluation rubrics

3. **Integrate with AI Models**
   - Register your own AI models
   - Configure API endpoints
   - Set up evaluation pipelines

4. **Deploy to Production**
   - Set up PostgreSQL database
   - Configure production environment
   - Set up monitoring and logging

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

For detailed development information, see `DEVELOPMENT.md`.

## 📞 Support

- Create an issue on GitHub
- Check the troubleshooting section above
- Review the API documentation
- Consult the development guide

---

**Happy coding! 🚀**

