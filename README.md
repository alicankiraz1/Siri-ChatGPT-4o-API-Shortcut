# 🌊 Neptune - AI-Powered Siri Assistant

<div align="center">
  <img src="./media/logos/Neptunev1.0.png" width="300" height="300" alt="Neptune Logo">

  [![Version](https://img.shields.io/badge/version-2.0-blue.svg)](https://github.com/alicankiraz1/Siri-ChatGPT-4o-API-Shortcut)
  [![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-412991.svg)](https://openai.com/)
  [![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
  [![Apple Shortcuts](https://img.shields.io/badge/platform-iOS%20%7C%20macOS-lightgrey.svg)](https://support.apple.com/guide/shortcuts/welcome/ios)
</div>

## 📖 About

**Neptune** transforms your Siri into an intelligent AI assistant powered by OpenAI's latest GPT-4o model. Seamlessly integrate advanced AI capabilities directly into your Apple devices through Apple Shortcuts, enabling continuous conversations, intelligent responses, and a truly personalized AI experience.

### ✨ Key Features

- 🎯 **Continuous Conversations** - Keep chatting without reactivating Siri
- 🧠 **GPT-4o Powered** - Latest and most advanced OpenAI model
- 🌍 **Multi-language Support** - Turkish & English (more coming soon)
- 🎨 **Multiple Modes** - General chat, code assistant, translator, and more
- 💬 **Context Memory** - Remembers your conversation history
- 🚀 **Fast & Reliable** - Optimized for quick responses
- 🔒 **Privacy First** - Your API key stays on your device
- 📱 **Cross-platform** - Works on iPhone, iPad, Mac, Apple Watch, and HomePod

## 🚀 Quick Start

### Prerequisites

- iOS 15.0+ / macOS 12.0+ or later
- Active OpenAI API account
- OpenAI API key ([Get one here](https://platform.openai.com/api-keys))

> **Important:** ChatGPT Plus subscription does NOT include API access. You need to add credits to your OpenAI account separately.

### Installation

1. **Choose Your Language**
   - 🇹🇷 Turkish: [Hadi Güçlen](./shortcuts/v1.0/Hadi%20Güçlen.shortcut)
   - 🇬🇧 English: [Summon the Force](./shortcuts/v1.0/Summon%20the%20force.shortcut)

2. **Download & Install**
   - Tap the link above on your iOS device
   - Click "Get Shortcut"
   - Allow the shortcut to be added

3. **Configure API Key**
   - Open the Shortcuts app
   - Find "Neptune" shortcut
   - Tap the ⋯ (three dots) to edit
   - Replace `YOUR-API-KEY` with your actual OpenAI API key
   - Tap "Done"

4. **Activate with Siri**
   - Say: *"Hey Siri, Summon the Force!"* (English)
   - Or: *"Hey Siri, Hadi Güçlen!"* (Turkish)

📚 **Need detailed instructions?** Check out our [Setup Guide](./docs/SETUP.md)

## 🎬 Demo

<div align="center">
  <img src="./media/PoC.gif" alt="Neptune Demo" width="300">
</div>

## 🆕 What's New in v2.0

### Enhanced Features
- ✅ Updated to GPT-4o (latest model)
- ✅ Improved error handling and retry logic
- ✅ Better conversation context management
- ✅ Cost tracking and token usage display
- ✅ Multiple conversation modes
- ✅ Faster response times
- ✅ Comprehensive documentation

### Coming Soon
- 🔄 GPT-4o Vision integration (image analysis)
- 🔊 Text-to-speech responses
- 📝 Integration with Apple Notes
- 📅 Calendar and Reminders integration
- 🌐 Web search capabilities
- 🎨 Custom personality modes

## 💡 Usage Examples

### Basic Conversation
```
You: "Hey Siri, Summon the Force!"
Siri: "I'm listening..."
You: "What's the weather like today?"
Neptune: "I'll help you with that! However, I don't have real-time data access..."
Siri: "Any other questions?"
You: "Yes, write me a Python function to calculate factorial"
Neptune: "Here's a Python function..."
```

### Code Assistant Mode
```
You: "Help me debug this JavaScript code"
You: "Explain React hooks to me"
You: "Write a SQL query for..."
```

### Creative Writing
```
You: "Write me a short story about..."
You: "Help me compose an email"
You: "Generate ideas for..."
```

## 📊 Cost Information

Neptune uses OpenAI's API which charges based on token usage:

| Model | Input | Output | Typical Cost per Conversation |
|-------|-------|--------|-------------------------------|
| GPT-4o | $5.00/1M tokens | $15.00/1M tokens | $0.01 - $0.05 |
| GPT-4o-mini | $0.150/1M tokens | $0.600/1M tokens | $0.001 - $0.005 |

💰 **Pro Tip:** Start with GPT-4o-mini for everyday tasks and switch to GPT-4o for complex queries.

📈 [Full Cost Calculator](./docs/COST-CALCULATOR.md)

## 🔧 Configuration

### Changing the AI Model

Edit your shortcut and find the API request section:
```json
{
  "model": "gpt-4o",  // Change to: gpt-4o-mini, gpt-4-turbo, etc.
  "temperature": 0.7,  // Creativity (0.0-2.0)
  "max_tokens": 1000   // Response length
}
```

### Customizing Behavior

Adjust these parameters for different experiences:
- **Temperature (0.0-2.0):** Higher = more creative, Lower = more focused
- **Max Tokens:** Maximum response length (1 token ≈ 4 characters)
- **System Message:** Define AI personality and behavior

## 📚 Documentation

- 📖 [Detailed Setup Guide](./docs/SETUP.md)
- ❓ [Frequently Asked Questions](./docs/FAQ.md)
- 🔧 [Troubleshooting Guide](./docs/TROUBLESHOOTING.md)
- 💰 [Cost Calculator & Optimization](./docs/COST-CALCULATOR.md)
- 🔒 [Privacy Policy](./docs/PRIVACY.md)
- ⚡ [Quick Commands](./docs/QUICK-COMMANDS.md)
- 💬 [Example Conversations](./examples/sample-conversations.md)

## 🛠️ Advanced Features

### Quick Commands (Coming Soon)

Create specialized shortcuts for specific tasks:
- **Translate** - Instant translation between languages
- **Summarize** - Condense long texts
- **Code Helper** - Programming assistance
- **Email Writer** - Professional email composition

### Integration Examples

```bash
# Use with other shortcuts
- "Get weather → Send to Neptune → Create calendar event"
- "Take photo → Analyze with GPT-4 Vision → Save to Notes"
- "Record voice memo → Transcribe → Summarize with Neptune"
```

## ❗ Common Issues & Solutions

### "Invalid API Key"
- Verify your API key at [OpenAI Platform](https://platform.openai.com/api-keys)
- Ensure you've added credits to your account

### "Rate Limit Exceeded"
- You're making too many requests. Wait a few seconds
- Consider upgrading your OpenAI plan

### "Timeout Error"
- Check your internet connection
- Try again with a shorter prompt

🔍 More solutions in [Troubleshooting Guide](./docs/TROUBLESHOOTING.md)

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. 🌟 Star this repository
2. 🐛 Report bugs via [Issues](https://github.com/alicankiraz1/Siri-ChatGPT-4o-API-Shortcut/issues)
3. 💡 Suggest features
4. 🔀 Submit pull requests
5. 📖 Improve documentation
6. 🌍 Add translations for more languages

## 🗺️ Roadmap

### Phase 1 (Current)
- [x] Basic GPT-4o integration
- [x] Continuous conversation
- [x] Multi-language support
- [x] Comprehensive documentation

### Phase 2 (Q4 2024)
- [ ] GPT-4o Vision support
- [ ] Text-to-speech integration
- [ ] Quick command library
- [ ] Advanced error handling

### Phase 3 (Q1 2025)
- [ ] Apple ecosystem integration
- [ ] Custom personality modes
- [ ] Web dashboard
- [ ] Usage analytics

## 📱 Compatibility

| Platform | Status | Notes |
|----------|--------|-------|
| iPhone | ✅ Full Support | iOS 15.0+ |
| iPad | ✅ Full Support | iPadOS 15.0+ |
| Mac | ✅ Full Support | macOS 12.0+ |
| Apple Watch | ⚠️ Limited | Voice only |
| HomePod | ⚠️ Limited | Voice only |

## 🙏 Acknowledgments

- OpenAI for the incredible GPT-4o model
- Apple for the Shortcuts platform
- All contributors and users

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 💬 Support & Community

- 🐛 [Report Issues](https://github.com/alicankiraz1/Siri-ChatGPT-4o-API-Shortcut/issues)
- 💡 [Feature Requests](https://github.com/alicankiraz1/Siri-ChatGPT-4o-API-Shortcut/issues/new)
- 📧 Contact: [Your Email]
- 🌟 [Star on GitHub](https://github.com/alicankiraz1/Siri-ChatGPT-4o-API-Shortcut)

## ⚠️ Disclaimer

Neptune is an independent project and is not affiliated with, endorsed by, or associated with Apple Inc. or OpenAI. Use of OpenAI's API is subject to their [Terms of Service](https://openai.com/policies/terms-of-use) and [Usage Policies](https://openai.com/policies/usage-policies).

---

<div align="center">

**Made with ❤️ by the Neptune Team**

[⬆ Back to Top](#-neptune---ai-powered-siri-assistant)

</div>
