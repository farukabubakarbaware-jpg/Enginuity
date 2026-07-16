# Enginuity

An AI-powered engineering assistant that helps students and working engineers solve problems and guides them step-by-step through practicals.

## Project Overview

Enginuity leverages the Claude API to provide intelligent tutoring and problem-solving assistance across various engineering disciplines. The platform includes:

- **AI-Powered Chat Interface**: Real-time conversation with Claude for problem-solving and guidance
- **Usage Limiting**: Free-tier users get 300 messages per month
- **User Authentication**: Signup/login with usage tracking
- **Multi-Discipline Support**: Tailored responses for different engineering fields

## Tech Stack

### Backend
- **Python 3.11+**
- **FastAPI** - modern async web framework
- **SQLAlchemy** - ORM for database operations
- **Anthropic SDK** - Claude API integration
- **PostgreSQL/Supabase** - database

### Frontend
- **React 18** - UI library
- **Vite** - build tool
- **Tailwind CSS** - styling
- **Axios** - HTTP client

## Project Structure

```
Enginuity/
├── backend/                    # Python FastAPI backend
│   ├── app/
│   │   ├── main.py            # FastAPI application entry point
│   │   ├── config.py          # Configuration and environment variables
│   │   ├── api/               # API route handlers
│   │   ├── core/              # Core business logic
│   │   ├── models/            # SQLAlchemy database models
│   │   ├── db/                # Database setup and migrations
│   │   └── schemas/           # Pydantic request/response models
│   ├── tests/                 # Unit and integration tests
│   ├── .env.example           # Example environment variables
│   ├── requirements.txt       # Python dependencies
│   └── Dockerfile             # Docker configuration
│
├── frontend/                  # React + Vite frontend
│   ├── src/
│   │   ├── main.jsx           # React entry point
│   │   ├── App.jsx            # Root component
│   │   ├── pages/             # Page components
│   │   ├── components/        # Reusable UI components
│   │   ├── hooks/             # Custom React hooks
│   │   ├── api/               # API client utilities
│   │   └── styles/            # Global styles
│   ├── public/                # Static assets
│   ├── package.json           # Node dependencies
│   ├── vite.config.js         # Vite configuration
│   └── tailwind.config.js     # Tailwind CSS configuration
│
└── README.md                  # This file
```

## Getting Started

### Prerequisites
- Python 3.11+
- Node.js 16+
- PostgreSQL or Supabase account
- Anthropic API key

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\\Scripts\\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Configure environment variables:
   ```bash
   cp .env.example .env
   ```
   Update `.env` with:
   - `ANTHROPIC_API_KEY` - your Claude API key
   - `DATABASE_URL` - your PostgreSQL/Supabase connection string
   - `SECRET_KEY` - JWT secret for authentication

5. Run database migrations (when migrations are set up):
   ```bash
   alembic upgrade head
   ```

6. Start the development server:
   ```bash
   uvicorn app.main:app --reload
   ```

   The API will be available at `http://localhost:8000`
   API documentation: `http://localhost:8000/docs`

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create `.env.local` (if needed):
   ```bash
   VITE_API_URL=http://localhost:8000
   ```

4. Start the development server:
   ```bash
   npm run dev
   ```

   The frontend will be available at `http://localhost:5173`

## API Endpoints

### Authentication
- `POST /api/auth/signup` - Create new account
- `POST /api/auth/login` - User login

### Chat
- `POST /api/chat` - Send message to Claude
- `GET /api/chat/history` - Retrieve conversation history

### Users
- `GET /api/users/profile` - Get user profile and usage stats
- `GET /api/users/usage` - Check remaining messages

## Development Notes

- All backend business logic is placeholder/starter code and will be implemented progressively
- The frontend components are shells awaiting implementation of UI and logic
- Database migrations will be managed through Alembic
- API documentation is auto-generated at `/docs` (Swagger UI)

## Next Steps

1. Implement authentication logic (JWT tokens, password hashing)
2. Wire up Claude API integration in chat endpoint
3. Implement usage limiting and quota tracking
4. Build chat UI components and real-time messaging
5. Add discipline-specific system prompts
6. Set up database migrations
7. Add comprehensive error handling and logging

## License

MIT
