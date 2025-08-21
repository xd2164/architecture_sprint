# Development Guide

This guide provides detailed instructions for developers working on the SocraticLM-BaaS project.

## 🛠️ Development Environment Setup

### Prerequisites

1. **Python 3.8+**
   ```bash
   python --version
   ```

2. **Node.js 16+**
   ```bash
   node --version
   npm --version
   ```

3. **Git**
   ```bash
   git --version
   ```

### Initial Setup

1. **Clone and setup the project**
   ```bash
   git clone <repository-url>
   cd SocraticLM-BaaS
   python setup.py
   ```

2. **Create virtual environment (recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Install frontend dependencies**
   ```bash
   cd frontend
   npm install
   cd ..
   ```

## 🚀 Running the Application

### Quick Start
```bash
./start.sh
```

### Manual Start

1. **Start Backend**
   ```bash
   cd api
   uvicorn main:app --reload --host 0.0.0.0 --port 8000
   ```

2. **Start Frontend** (in another terminal)
   ```bash
   cd frontend
   npm run dev
   ```

3. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:8000
   - API Docs: http://localhost:8000/docs

## 📁 Project Structure

```
SocraticLM-BaaS/
├── api/                    # FastAPI backend
│   └── main.py            # Main application entry point
├── core/                   # Core business logic
│   ├── config.py          # Configuration settings
│   ├── database.py        # Database connection and setup
│   ├── models.py          # SQLAlchemy models
│   └── schemas.py         # Pydantic schemas
├── evaluation/            # Evaluation engine
│   └── engine.py          # Evaluation logic
├── frontend/              # React frontend
│   ├── src/
│   │   ├── api/           # API client
│   │   ├── components/    # React components
│   │   ├── pages/         # Page components
│   │   └── types/         # TypeScript types
│   └── package.json
├── models/                # ML models and simulators
│   └── student_simulator.py
└── SocraticLM/            # SocraticLM framework
```

## 🔧 Development Workflow

### Backend Development

1. **Code Style**
   ```bash
   # Format code
   black .
   isort .
   
   # Lint code
   flake8
   ```

2. **Testing**
   ```bash
   # Run tests
   pytest
   
   # Run with coverage
   pytest --cov=.
   ```

3. **Database Migrations**
   ```bash
   # Create migration
   alembic revision --autogenerate -m "Description"
   
   # Apply migration
   alembic upgrade head
   ```

### Frontend Development

1. **Code Style**
   ```bash
   cd frontend
   
   # Format code
   npm run format
   
   # Lint code
   npm run lint
   ```

2. **Testing**
   ```bash
   # Run tests
   npm test
   
   # Run tests in watch mode
   npm run test:watch
   ```

3. **Type Checking**
   ```bash
   # Check TypeScript types
   npm run type-check
   ```

## 🗄️ Database Development

### Local Database Setup

1. **SQLite (Development)**
   ```bash
   # Database will be created automatically
   python -c "from core.database import init_db; init_db()"
   ```

2. **PostgreSQL (Production)**
   ```bash
   # Install PostgreSQL
   # Create database
   createdb tutorbench
   
   # Update .env with PostgreSQL URL
   DATABASE_URL=postgresql://user:password@localhost/tutorbench
   ```

### Database Schema

Key tables:
- `tutor_sessions` - Stores session data and dialog history
- `student_personas` - Student characteristics and behaviors
- `problem_templates` - Predefined problem templates
- `evaluation_rubrics` - Evaluation criteria
- `session_evaluations` - Evaluation results
- `model_registry` - Registered AI models

## 🔍 Debugging

### Backend Debugging

1. **Enable debug mode**
   ```bash
   # In .env file
   DEBUG=true
   LOG_LEVEL=DEBUG
   ```

2. **Use FastAPI debugger**
   ```bash
   uvicorn main:app --reload --log-level debug
   ```

3. **Database debugging**
   ```bash
   # Enable SQL logging
   export SQLALCHEMY_ECHO=true
   ```

### Frontend Debugging

1. **React Developer Tools**
   - Install browser extension
   - Use React DevTools for component inspection

2. **Network debugging**
   - Use browser DevTools Network tab
   - Check API requests and responses

3. **State debugging**
   - Use React Query DevTools
   - Monitor state changes

## 🧪 Testing

### Backend Testing

1. **Unit Tests**
   ```bash
   # Run all tests
   pytest
   
   # Run specific test file
   pytest tests/test_api.py
   
   # Run with verbose output
   pytest -v
   ```

2. **Integration Tests**
   ```bash
   # Run integration tests
   pytest tests/integration/
   ```

3. **API Testing**
   ```bash
   # Use FastAPI test client
   pytest tests/test_api.py -v
   ```

### Frontend Testing

1. **Unit Tests**
   ```bash
   cd frontend
   npm test
   ```

2. **Component Tests**
   ```bash
   npm run test:components
   ```

3. **E2E Tests**
   ```bash
   npm run test:e2e
   ```

## 📊 Monitoring and Logging

### Backend Logging

1. **Log Levels**
   - DEBUG: Detailed debugging information
   - INFO: General information
   - WARNING: Warning messages
   - ERROR: Error messages
   - CRITICAL: Critical errors

2. **Log Configuration**
   ```python
   # In core/config.py
   LOG_LEVEL = "INFO"
   ```

### Frontend Monitoring

1. **Error Tracking**
   - Use browser console for errors
   - Implement error boundaries
   - Use React Query error handling

2. **Performance Monitoring**
   - Use React DevTools Profiler
   - Monitor bundle size
   - Track API response times

## 🔒 Security

### Backend Security

1. **Environment Variables**
   - Never commit sensitive data
   - Use strong secret keys
   - Rotate API keys regularly

2. **Input Validation**
   - Use Pydantic schemas
   - Validate all inputs
   - Sanitize user data

3. **Authentication**
   - Implement JWT tokens
   - Use secure password hashing
   - Implement rate limiting

### Frontend Security

1. **API Security**
   - Use HTTPS in production
   - Validate API responses
   - Handle errors gracefully

2. **XSS Prevention**
   - Sanitize user inputs
   - Use React's built-in XSS protection
   - Implement Content Security Policy

## 🚀 Deployment

### Development Deployment

1. **Local Docker**
   ```bash
   docker-compose up --build
   ```

2. **Production Docker**
   ```bash
   docker-compose -f docker-compose.yml --profile production up --build
   ```

### Production Deployment

1. **Environment Setup**
   - Set production environment variables
   - Configure SSL certificates
   - Set up monitoring

2. **Database Migration**
   ```bash
   alembic upgrade head
   ```

3. **Static Files**
   ```bash
   cd frontend
   npm run build
   ```

## 🤝 Contributing

### Code Review Process

1. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make Changes**
   - Follow coding standards
   - Add tests
   - Update documentation

3. **Submit Pull Request**
   - Describe changes clearly
   - Include tests
   - Update documentation

### Commit Guidelines

Use conventional commits:
- `feat:` New features
- `fix:` Bug fixes
- `docs:` Documentation changes
- `style:` Code style changes
- `refactor:` Code refactoring
- `test:` Test changes
- `chore:` Maintenance tasks

## 📚 Resources

### Documentation
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [React Documentation](https://react.dev/)
- [TypeScript Documentation](https://www.typescriptlang.org/)
- [Tailwind CSS Documentation](https://tailwindcss.com/)

### Tools
- [Postman](https://www.postman.com/) - API testing
- [Insomnia](https://insomnia.rest/) - API client
- [DBeaver](https://dbeaver.io/) - Database client

### Learning Resources
- [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/)
- [React Tutorial](https://react.dev/learn)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)

