# Telegram Recent Message Fetcher

A simple tool to fetch recent messages from Telegram official account.

## 🚀 Usage

```bash
# Install dependencies
pip install -r requirements.txt

# Fetch messages from last 1 hour
python telegram_recent_fetcher.py
```

## 📁 Files

- `telegram_recent_fetcher.py` - Main script
- `config.py` - Configuration settings
- `session_manager.py` - Session management
- `storage.py` - Data storage and export
- `account_detector.py` - Official account detection
- `requirements.txt` - Python dependencies
- `telegram_session.txt` - Session file
- `scraped_messages/` - Output directory

## ⚙️ Configuration

In `.env` file:

```env
TELEGRAM_API_ID=your_api_id
TELEGRAM_API_HASH=your_api_hash
```

## 🎯 Features

- ✅ Only Telegram official account (chat_id: 777000)
- ✅ Recent messages from last N hours
- ✅ JSON/CSV output formats
- ✅ Fast and simple execution
