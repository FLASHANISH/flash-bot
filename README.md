# Flash Bot - Advanced WhatsApp Multi-Device Bot 🚀

A powerful WhatsApp Multi-Device bot with 85+ commands and extensive features for group management, entertainment, media processing, and more.

## ✨ Features

- 🎯 **85+ Commands** - AI chat, media downloads, group management, games, and utilities
- 🛡️ **Anti-spam Protection** - Anti-link, anti-delete, anti-bad words, anti-call
- 🎮 **Entertainment** - Games, memes, jokes, trivia, dare/truth, and more
- 📱 **Media Processing** - Stickers, image editing, text-to-speech, remini
- 🔧 **Group Management** - Promote, demote, kick, mute, tag all, and welcome messages
- 🎵 **Music & Video** - YouTube downloads, Spotify info, lyrics finder
- 🌐 **Social Media** - Instagram, TikTok, Facebook downloader
- 🤖 **AI Integration** - ChatBot, image generation, character AI
- ⚡ **Performance Optimized** - Memory efficient with multiple startup options

## 📋 Prerequisites

- **Node.js** >= 18.0.0
- **Git**
- **FFmpeg** (for media processing)
- WhatsApp account for bot

## 🚀 Quick Setup Commands (Windows PowerShell)

### 1. Install Prerequisites
```powershell
# Install Node.js (if not installed)
winget install OpenJS.NodeJS

# Install Git (if not installed) 
winget install Git.Git

# Install FFmpeg
winget install Gyan.FFmpeg
```

### 2. Clone and Setup
```powershell
# Clone the repository
git clone https://github.com/FLASHANISH/flash-bot.git
cd flash-bot

# Install dependencies
npm install --legacy-peer-deps

# Alternative install methods if above fails:
# npm install --force
# npm run install:panel
```

### 3. Configuration

1. **Edit config.js** - Add your bot settings:
```javascript
// Update these values in config.js
global.owner = ['your-phone-number'] // Your WhatsApp number
global.botname = 'Flash Bot'
global.ownername = 'Your Name'
```

2. **Add Session File** - Place your WhatsApp session credentials in the `session/` folder

### 4. Start the Bot
```powershell
# Standard start
npm start

# Optimized start (recommended for production)
npm run start:optimized

# Clean start (clears cache first)
npm run start:clean

# Fresh start (resets session)
npm run start:fresh
```

## 📁 Project Structure

```
flash-bot/
├── commands/         # 85+ bot commands
├── lib/             # Utility functions and helpers
├── data/            # JSON data storage
├── assets/          # Bot images and stickers
├── session/         # WhatsApp session files
├── config.js        # Bot configuration
├── settings.js      # Bot settings
├── main.js          # Main bot logic
└── index.js         # Entry point
```

## 🎯 Key Commands

### Basic Commands
- `.help` - Show all commands
- `.ping` - Check bot latency
- `.alive` - Check if bot is running
- `.settings` - Configure bot settings

### Group Management
- `.promote @user` - Promote user to admin
- `.demote @user` - Demote admin to member
- `.kick @user` - Remove user from group
- `.tagall` - Tag all members
- `.antilink on/off` - Toggle anti-link protection

### Entertainment
- `.meme` - Random memes
- `.joke` - Random jokes
- `.dare` - Dare challenges
- `.truth` - Truth questions
- `.trivia` - Trivia quiz

### Media & Downloads
- `.play <song>` - Download music
- `.video <query>` - Download videos
- `.ig <url>` - Download Instagram content
- `.tiktok <url>` - Download TikTok videos
- `.sticker` - Convert image to sticker

### AI & Utilities
- `.ai <message>` - Chat with AI
- `.imagine <prompt>` - Generate AI images
- `.translate <text>` - Translate text
- `.weather <city>` - Get weather info

## 🔧 Configuration Options

### Available Scripts in package.json:
- `npm start` - Basic start
- `npm run start:optimized` - Memory optimized start
- `npm run start:clean` - Clean cache and start
- `npm run start:fresh` - Reset session and start
- `npm run cleanup` - Clear temporary files
- `npm run reset-session` - Reset WhatsApp session

### Environment Variables (optional):
Create a `.env` file:
```env
SESSION_ID=your_session_id
PREFIX=.
OWNER_NUMBER=your_number
```

## 🛠️ Troubleshooting

### Common Issues:

1. **Installation Errors:**
```powershell
# Clear npm cache
npm cache clean --force

# Use legacy peer deps
npm install --legacy-peer-deps
```

2. **Session Issues:**
```powershell
# Reset session
npm run reset-session
```

3. **Memory Issues:**
```powershell
# Use optimized start
npm run start:optimized
```

## 📱 Getting Session Credentials

1. Run the bot for the first time
2. Scan the QR code with WhatsApp Web
3. Session file will be automatically saved
4. Bot will restart and connect

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes  
4. Submit a pull request

## 📄 License

This project is licensed under the ISC License.

## ⚠️ Disclaimer

This bot is for educational purposes. Use responsibly and follow WhatsApp's Terms of Service.

## 🆘 Support

For issues and support:
- Create an issue on GitHub
- Check existing issues for solutions

---

**Happy Botting! 🎉**

Made with ❤️ by FLASHANISH