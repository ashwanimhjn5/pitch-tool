<<<<<<< HEAD
# Ruthless VC - Brutally Honest Startup Evaluation

A full-stack web application that provides comprehensive, brutally honest VC-style feedback on startup ideas using Claude AI.

## 🔒 Security Features

- **API Key Protection**: The Anthropic API key is stored securely on the server-side in environment variables
- **Backend Proxy**: All API calls go through a Node.js backend, never exposing the key to the frontend
- **No Client-Side Secrets**: The frontend HTML/JS contains zero sensitive information

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ installed
- An Anthropic API key from [console.anthropic.com](https://console.anthropic.com)

### Installation

1. **Install dependencies**
```bash
npm install
```

2. **Configure environment variables**
The `.env` file is already set up with your API key. For production, make sure to:
- Keep `.env` file secure and never commit it to git
- Set environment variables directly on your hosting platform

3. **Run locally**
```bash
npm start
```

Visit `http://localhost:3000` in your browser.

### Development Mode

For auto-restart on file changes:
```bash
npm run dev
```

## 📁 Project Structure

```
ruthless-vc-app/
├── server.js           # Express backend with API proxy
├── public/
│   └── index.html     # Frontend (no secrets)
├── .env               # Environment variables (API key)
├── .gitignore         # Prevents committing secrets
├── package.json       # Dependencies
└── README.md          # This file
```

## 🌐 Deployment Options

### Option 1: Heroku

1. Install Heroku CLI and login:
```bash
heroku login
```

2. Create a new Heroku app:
```bash
heroku create your-app-name
```

3. Set the API key as an environment variable:
```bash
heroku config:set ANTHROPIC_API_KEY=your_api_key_here
```

4. Deploy:
```bash
git init
git add .
git commit -m "Initial commit"
git push heroku main
```

### Option 2: Vercel

1. Install Vercel CLI:
```bash
npm i -g vercel
```

2. Deploy:
```bash
vercel
```

3. Add environment variable in Vercel dashboard:
   - Go to your project settings
   - Add `ANTHROPIC_API_KEY` with your API key

### Option 3: Railway

1. Create account at [railway.app](https://railway.app)
2. Create new project from GitHub repo
3. Add environment variable `ANTHROPIC_API_KEY` in project settings
4. Deploy automatically

### Option 4: DigitalOcean App Platform

1. Connect your GitHub repository
2. Set environment variable `ANTHROPIC_API_KEY`
3. Deploy

### Option 5: Render

1. Create account at [render.com](https://render.com)
2. Create new Web Service from GitHub
3. Add environment variable `ANTHROPIC_API_KEY`
4. Deploy

## 🔐 Security Best Practices

1. **Never commit `.env` file** - It's in `.gitignore` by default
2. **Use environment variables on hosting platforms** - Don't hardcode the API key
3. **Monitor API usage** at console.anthropic.com to detect unauthorized usage
4. **Set spending limits** in your Anthropic account
5. **Rotate API keys periodically** for security

## 💰 Cost Management

Each evaluation costs approximately $0.50-1.50 depending on response length. To control costs:

1. Set spending limits in your Anthropic account dashboard
2. Monitor usage regularly
3. Consider adding rate limiting to the backend if making this public
4. Add authentication if you want to restrict access

## 🛠️ Customization

### Changing the Model
Edit `server.js` line with `model: 'claude-sonnet-4-20250514'` to use different models:
- `claude-opus-4-20250514` - Most capable, higher cost
- `claude-sonnet-4-20250514` - Balanced (current)
- `claude-haiku-4-20250514` - Fastest, lower cost

### Adjusting Response Length
Edit `max_tokens` in `server.js`:
- Current: 8000 for initial evaluation, 2000 for follow-ups
- Increase for longer responses (costs more)
- Decrease for shorter responses (costs less)

## 📝 License

MIT

## 🆘 Support

For issues or questions:
1. Check the Anthropic API status at status.anthropic.com
2. Review your API key permissions at console.anthropic.com
3. Check server logs for errors

## 🎯 Features

- ✅ 16-section comprehensive startup evaluation
- ✅ Historical pattern matching with real company examples
- ✅ Market sizing with TAM/SAM/SOM calculations
- ✅ Investment verdict (Pass/Weak Maybe/Strong Maybe/Investable/Highly Compelling)
- ✅ Follow-up question support with conversation memory
- ✅ Beautiful, production-grade UI with animations
- ✅ Fully responsive design
- ✅ Secure API key management
=======
# Pitch-Evaluation
>>>>>>> d775c301d6dc30bf15c097380042c0d93632d51c
