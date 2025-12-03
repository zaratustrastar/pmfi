# Polymarket Trading Bot

Automated trading bot for Polymarket prediction markets.

## Features
- Detects new markets automatically
- Places ladder buy orders (1-3 cents)
- Accumulates fills until 10 shares
- Places sell at 3x profit
- Keeps remaining shares as moonbag
- Telegram notifications
- Auto-cancels stale orders after 12 hours

## Setup
1. Copy `.env.example` to `.env`
2. Fill in your credentials
3. `pip install -r requirements.txt`
4. Set up systemd services from `systemd/` folder
5. Run `python order_monitor.py`
