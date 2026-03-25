# 🚀 Binance Futures Testnet Trading Bot

## 📌 Overview
A simple CLI-based Python trading bot that places MARKET and LIMIT orders on Binance Futures Testnet (USDT-M). Built with clean structure, input validation, logging, and error handling.

---

## ⚙️ Features
- MARKET & LIMIT orders  
- BUY / SELL support  
- CLI input (argparse)  
- Input validation  
- Logging (requests, responses, errors)  
- Exception handling  

---

## 🛠️ Tech Stack
Python 3.x, python-binance, argparse, logging, dotenv

---

## 📂 Project Structure
trading_bot/
├── bot/
│ ├── client.py
│ ├── orders.py
│ ├── validators.py
│ ├── logging_config.py
├── cli.py
├── requirements.txt
├── README.md
└── trading_bot.log

---

## ⚙️ Setup

```bash
git clone https://github.com/your-username/binance-trading-bot.git
cd trading_bot
pip install -r requirements.txt
```
---

## Create a .env file:

API_KEY=your_api_key
API_SECRET=your_secret_key
---

## Usage
Market Order:
python cli.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.001
Limit Order:
python cli.py --symbol BTCUSDT --side SELL --type LIMIT --quantity 0.001 --price 60000
