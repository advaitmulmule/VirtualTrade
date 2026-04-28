# 📈 VirtualTrade — Stock Market Simulator

A full-stack MERN application that lets users practice stock trading with virtual currency in a risk-free, gamified environment. Built with real-time market data, interactive quizzes, and an AI-powered assistant.

---

## ✨ Highlights

- **Zero-Risk Trading** — Buy & sell stocks using virtual funds with live market prices
- **Gamified Learning** — Earn virtual currency by completing stock market quizzes
- **AI Assistant** — Get trading tips, stock insights, and financial term explanations via chatbot
- **Competitive Leaderboard** — Compete with other users based on portfolio performance & quiz scores
- **Secure Auth** — JWT-based authentication with password recovery flow

---

## 🏗 Architecture

```
VirtualTrade/
├── client/                    # React.js Frontend
│   ├── src/
│   │   ├── components/        # Reusable UI (Charts, ChatBot, Ticker Search, Modals)
│   │   ├── pages/             # Route-level views (Dashboard, Portfolio, Trade, Quiz)
│   │   ├── api/               # API service layer (auth, stocks, transactions, quiz)
│   │   ├── redux/             # State management (user, sidebar, dark mode)
│   │   └── utils/             # Helpers (date formatting, stock data processing)
│   └── public/                # Static assets
│
└── server/                    # Express.js Backend
    ├── controllers/           # Route handlers (auth, portfolio, quiz, transactions)
    ├── models/                # Mongoose schemas (User, Transaction)
    ├── routes/                # API route definitions
    ├── middleware/             # JWT auth middleware
    ├── service/               # Business logic layer
    └── config/                # Database connection
```

---

## 🛠 Tech Stack

| Layer | Technologies |
|-------|-------------|
| **Frontend** | React.js, Material UI (MUI), Redux, React Router, Axios |
| **Backend** | Node.js, Express.js, Mongoose |
| **Database** | MongoDB |
| **Market Data** | Alpha Vantage API (real-time stock prices & OHLCV) |
| **Auth** | JWT (JSON Web Tokens), bcrypt |
| **AI** | Integrated chatbot for trading assistance |

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v16+)
- MongoDB instance (local or Atlas)
- [Alpha Vantage API Key](https://www.alphavantage.co/support/#api-key) (free tier available)

### Setup

```bash
# Clone the repository
git clone https://github.com/advaitmulmule/VirtualTrade.git
cd VirtualTrade

# Install server dependencies
cd server && npm install

# Install client dependencies
cd ../client && npm install
```

### Environment Configuration

Create `server/.env`:
```env
MONGO_URI=<your-mongodb-connection-string>
JWT_SECRET=<your-jwt-secret>
ALPHA_VANTAGE_API_KEY=<your-api-key>
```

### Run the Application

```bash
# Terminal 1 — Start backend
cd server && npm start

# Terminal 2 — Start frontend
cd client && npm start
```

---

## 📱 Core Features

### Trading Engine
- Search any stock ticker with autocomplete
- View candlestick charts with OHLCV data
- Execute buy/sell orders with virtual balance
- Full transaction history with timestamps

### Portfolio Dashboard
- Real-time portfolio valuation
- Stock allocation breakdown (pie chart)
- Performance tracking with bar charts
- Profit/Loss analytics per holding

### Quiz & Rewards System
- Multiple-choice quizzes on market concepts
- Earn virtual currency for correct answers
- Mini leaderboard showing top performers
- Progressive difficulty levels

### AI Trading Assistant
- Natural language chat interface
- Stock information lookups
- Financial term explanations
- Trading strategy suggestions

---

## 🔮 Roadmap

- [ ] WebSocket integration for live price streaming
- [ ] Detailed P&L reports with exportable CSV
- [ ] Social feed — share trades and strategies
- [ ] AI-powered stock recommendations based on market trends
- [ ] Mobile-responsive PWA support

---

## 📄 License

This project is for educational purposes — designed to help users learn stock trading fundamentals in a practical, hands-on environment.
