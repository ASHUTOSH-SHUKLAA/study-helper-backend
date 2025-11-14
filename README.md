# Study Helper AI - Backend

Backend API for Study Helper AI - an AI-powered study assistant that generates summaries, quizzes, and study tips.

## 🚀 Features

- RESTful API with Express.js
- AI integration (OpenAI GPT / Google Gemini)
- Wikipedia API integration
- Generates 3-bullet summaries
- Creates multiple-choice quizzes
- Provides personalized study tips
- Math mode for quantitative problems
- Comprehensive error handling
- Mock data fallback

## 🛠️ Tech Stack

- **Runtime**: Node.js 18+
- **Framework**: Express.js
- **AI**: OpenAI API / Google Gemini API
- **External API**: Wikipedia REST API
- **Testing**: Custom test suite

## 📋 Prerequisites

- Node.js 18 or higher
- npm
- OpenAI API key OR Google Gemini API key

## 🔧 Setup

### 1. Install Dependencies

```bash
npm install
```

### 2. Environment Configuration

Create a `.env` file in the root directory:

```bash
cp .env.example .env
```

Edit `.env` and add your API keys:

```env
PORT=5000
NODE_ENV=development

# Choose your AI provider: openai or gemini
AI_PROVIDER=openai

# OpenAI Configuration
OPENAI_API_KEY=your_openai_api_key_here

# Google Gemini Configuration (alternative)
GEMINI_API_KEY=your_gemini_api_key_here

# CORS Configuration
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:5173
```

### 3. Get API Keys

**OpenAI (Recommended)**:
1. Go to [OpenAI Platform](https://platform.openai.com/api-keys)
2. Create an account or sign in
3. Generate a new API key
4. Copy and paste into `.env`

**Google Gemini (Alternative)**:
1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with Google account
3. Create an API key
4. Copy and paste into `.env`

### 4. Start the Server

```bash
npm start
```

Server will run on `http://localhost:5000`

## 📡 API Endpoints

### Health Check
```http
GET /health
```

Returns server status.

**Response:**
```json
{
  "status": "ok",
  "timestamp": "2025-11-14T01:47:00.000Z",
  "environment": "development"
}
```

### Generate Study Material
```http
GET /study?topic=<topic>&mode=<mode>
```

**Parameters:**
- `topic` (required): The subject to study
- `mode` (optional): Set to "math" for quantitative questions

**Example - Regular Mode:**
```bash
curl "http://localhost:5000/study?topic=photosynthesis"
```

**Example - Math Mode:**
```bash
curl "http://localhost:5000/study?topic=calculus&mode=math"
```

**Response:**
```json
{
  "success": true,
  "data": {
    "topic": "Photosynthesis",
    "summary": [
      "Point 1",
      "Point 2",
      "Point 3"
    ],
    "quiz": [
      {
        "question": "...",
        "options": ["A", "B", "C", "D"],
        "correctAnswer": 0
      }
    ],
    "studyTip": "...",
    "mode": "regular",
    "source": "https://..."
  }
}
```

## 🧪 Testing

Run the test suite:

```bash
npm test
```

Tests include:
- Health check endpoint
- Valid topic requests
- Math mode functionality
- Error handling
- Invalid inputs

## 📁 Project Structure

```
backend/
├── src/
│   ├── controllers/
│   │   └── studyController.js    # Request handling
│   ├── services/
│   │   ├── aiService.js          # AI integration
│   │   └── wikipediaService.js   # Wikipedia API
│   └── routes/
│       └── studyRoutes.js        # Route definitions
├── tests/
│   └── study.test.js             # Test suite
├── server.js                     # Entry point
├── package.json
├── .env.example
└── .gitignore
```

## 🚀 Deployment

### Deploy to Render

1. Push this repository to GitHub
2. Go to [Render](https://render.com)
3. Create a new Web Service
4. Connect your GitHub repository
5. Configure:
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
6. Add environment variables:
   - `NODE_ENV=production`
   - `AI_PROVIDER=openai`
   - `OPENAI_API_KEY=your_key`
   - `ALLOWED_ORIGINS=https://your-frontend-url.vercel.app`
7. Deploy

### Deploy to Railway

1. Push to GitHub
2. Go to [Railway](https://railway.app)
3. New Project → Deploy from GitHub
4. Select this repository
5. Add environment variables
6. Deploy

### Deploy to Heroku

1. Install Heroku CLI
2. Login: `heroku login`
3. Create app: `heroku create your-app-name`
4. Set environment variables:
   ```bash
   heroku config:set OPENAI_API_KEY=your_key
   heroku config:set AI_PROVIDER=openai
   ```
5. Deploy: `git push heroku main`

## 🔒 Security

- API keys stored in environment variables
- CORS configured for specific origins
- Input validation on all endpoints
- Error messages don't leak sensitive info
- Rate limiting recommended for production

## 🐛 Troubleshooting

### Port Already in Use
Change the PORT in `.env`:
```env
PORT=5001
```

### API Key Errors
- Verify key is correct (no extra spaces)
- Check API has available credits
- Try regenerating the key

### CORS Errors
Add your frontend URL to `ALLOWED_ORIGINS` in `.env`:
```env
ALLOWED_ORIGINS=http://localhost:3000,https://your-frontend.vercel.app
```

## 📝 Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `PORT` | No | Server port (default: 5000) |
| `NODE_ENV` | No | Environment (development/production) |
| `AI_PROVIDER` | Yes | AI provider (openai or gemini) |
| `OPENAI_API_KEY` | Conditional | OpenAI API key (if using OpenAI) |
| `GEMINI_API_KEY` | Conditional | Gemini API key (if using Gemini) |
| `ALLOWED_ORIGINS` | No | CORS allowed origins (comma-separated) |

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

MIT License - see LICENSE file for details

## 🔗 Related

- **Frontend Repository**: [study-helper-frontend](https://github.com/ASHUTOSH-SHUKLAA/study-helper-frontend)
- **Full Project**: [study-helper-ai](https://github.com/ASHUTOSH-SHUKLAA/study-helper-ai)

## 📞 Support

For issues or questions:
- Open a GitHub issue
- Check the API documentation
- Review test cases for examples

---

**Built with ❤️ for better learning**