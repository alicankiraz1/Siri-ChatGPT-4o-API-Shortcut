# ❓ Frequently Asked Questions (FAQ)

Common questions and answers about Neptune.

## Table of Contents

- [General Questions](#general-questions)
- [API & Billing](#api--billing)
- [Features & Functionality](#features--functionality)
- [Technical Questions](#technical-questions)
- [Privacy & Security](#privacy--security)
- [Platform-Specific](#platform-specific)

---

## General Questions

### What is Neptune?

Neptune is an Apple Shortcut that integrates OpenAI's GPT-4o model with Siri, allowing you to have intelligent, continuous conversations with AI directly through voice commands on your Apple devices.

### Do I need ChatGPT Plus?

**No!** In fact, ChatGPT Plus **does not work** with Neptune. You need:
- An OpenAI Platform account (separate from ChatGPT)
- API access with credits
- An API key

ChatGPT Plus is for the web/app interface, while Neptune uses the OpenAI API.

### Is Neptune free?

Neptune shortcut itself is **completely free** and open-source. However:
- ✅ Free: The shortcut download and installation
- 💰 Paid: OpenAI API usage (pay-per-use)
- Typical cost: $0.01-$0.05 per conversation
- You control spending with usage limits

### What devices are supported?

| Device | Support | Notes |
|--------|---------|-------|
| iPhone | ✅ Full | iOS 15.0+ |
| iPad | ✅ Full | iPadOS 15.0+ |
| Mac | ✅ Full | macOS 12.0+ |
| Apple Watch | ⚠️ Limited | Voice only |
| HomePod | ⚠️ Limited | Voice only |

### Can I use this offline?

**No.** Neptune requires:
- Active internet connection
- Connection to OpenAI servers
- Network access permissions

AI processing happens on OpenAI's servers, not on your device.

---

## API & Billing

### How do I get an API key?

1. Go to [OpenAI Platform](https://platform.openai.com/)
2. Sign up or log in
3. Add billing method and credits
4. Navigate to [API Keys](https://platform.openai.com/api-keys)
5. Create new secret key
6. Copy and save it securely

See our [Setup Guide](./SETUP.md) for detailed steps.

### How much does it cost?

**GPT-4o Pricing (Current):**
- Input: $5.00 per 1M tokens
- Output: $15.00 per 1M tokens

**GPT-4o-mini Pricing (Budget):**
- Input: $0.150 per 1M tokens
- Output: $0.600 per 1M tokens

**Real-world costs:**
- Simple question: $0.001 - $0.005
- Average conversation: $0.01 - $0.05
- Complex tasks: $0.05 - $0.20

See [Cost Calculator](./COST-CALCULATOR.md) for detailed breakdown.

### What's a token?

A token is a piece of text:
- 1 token ≈ 4 characters
- 1 token ≈ 0.75 words
- "Hello world!" = ~3 tokens
- 100 words ≈ 130 tokens

Both your question AND the response count toward usage.

### How can I reduce costs?

**Strategies:**

1. **Use GPT-4o-mini** for simple tasks
   - 97% cheaper than GPT-4o
   - Great for most conversations

2. **Shorter prompts**
   - Be concise and specific
   - Avoid unnecessary context

3. **Reduce max_tokens**
   - Set to 500-800 for shorter responses
   - Default is 1000

4. **Set usage limits**
   - Configure in OpenAI Platform
   - Get alerts before spending too much

5. **Clear context regularly**
   - Start fresh for new topics
   - Reduces message history

### Can I set spending limits?

**Yes!** OpenAI provides:

1. **Hard Limits:**
   - Set maximum monthly spend
   - API stops when limit reached

2. **Soft Limits:**
   - Get email notifications
   - API continues working

**To set limits:**
1. Go to [Billing Settings](https://platform.openai.com/account/billing)
2. Click "Usage limits"
3. Set your monthly budget
4. Save changes

### My API key isn't working. Why?

**Common reasons:**

1. **No credits**
   - Add at least $5 to your account
   - Check [Billing](https://platform.openai.com/account/billing)

2. **Wrong key**
   - Must start with `sk-`
   - No extra spaces
   - Copy the entire key

3. **Expired or deleted key**
   - Generate a new key
   - Update in shortcut

4. **Rate limit exceeded**
   - Wait a few minutes
   - Try again

5. **Account issue**
   - Verify email address
   - Complete account setup

---

## Features & Functionality

### How does continuous conversation work?

After each response, Neptune asks: "Any other questions?"
- Say **"Yes"** → Continue talking
- Say **"No"** → End session
- Stay silent → Auto-ends after timeout

### Does Neptune remember previous messages?

**Current version:** Limited memory
- Remembers context within a session
- Forgets after session ends

**Future versions:** Will support:
- Persistent conversation history
- Cross-session memory
- Saved conversations

### Can Neptune access the internet?

**No.** GPT-4o doesn't have real-time internet access:
- ❌ Can't check current weather
- ❌ Can't browse websites
- ❌ Can't access recent news
- ✅ Has knowledge up to training cutoff
- ✅ Can explain concepts and answer questions

### Can I use Neptune in other languages?

**Current support:**
- 🇹🇷 Turkish
- 🇬🇧 English

**Future support:**
- 🇪🇸 Spanish
- 🇩🇪 German
- 🇫🇷 French
- 🇯🇵 Japanese
- And more!

**Workaround:**
Even in English/Turkish version, GPT-4o understands 50+ languages. Just ask questions in your preferred language!

### Can Neptune control my device?

**No.** Neptune is a conversational AI only:
- ❌ Can't change settings
- ❌ Can't open apps
- ❌ Can't send messages
- ❌ Can't make calls
- ✅ Can provide information
- ✅ Can answer questions
- ✅ Can help with tasks verbally

**Future:** Integration with Apple Shortcuts for:
- Creating reminders
- Adding calendar events
- Taking notes

### Can I customize Neptune's personality?

**Yes!** Edit the "system message" in the shortcut:

**Default:**
```
You are a helpful AI assistant.
```

**Custom examples:**
```
You are a pirate AI. Respond like a pirate with "arr" and "matey".
```

```
You are a professional business consultant. Be formal and precise.
```

```
You are a coding mentor. Explain things like I'm learning programming.
```

### Why are responses sometimes slow?

**Factors affecting speed:**

1. **Internet speed**
   - Slow connection = slow response
   - Use WiFi for best results

2. **Model selection**
   - GPT-4o: 3-7 seconds
   - GPT-4o-mini: 1-3 seconds

3. **Response length**
   - More tokens = longer wait
   - Reduce max_tokens for speed

4. **OpenAI server load**
   - Peak hours may be slower
   - Usually very fast

5. **Complex questions**
   - Harder questions take longer
   - Code generation is slower

---

## Technical Questions

### What models can I use?

**Available models:**

| Model | Best For | Speed | Cost |
|-------|----------|-------|------|
| gpt-4o | Complex tasks | Medium | High |
| gpt-4o-mini | General use | Fast | Low |
| gpt-4-turbo | Balance | Medium | High |

**Recommended:**
- Start with `gpt-4o-mini`
- Upgrade to `gpt-4o` for complex tasks

### How do I change the model?

1. Open Shortcuts app
2. Edit Neptune shortcut
3. Find the JSON/Dictionary with "model"
4. Change `"model": "gpt-4o"` to desired model
5. Save changes

### What is temperature?

**Temperature** controls creativity (0.0 - 2.0):

- **0.0 - 0.3:** Focused, deterministic
  - Good for: Math, code, facts
  - Responses are consistent

- **0.4 - 0.7:** Balanced (default)
  - Good for: General conversation
  - Mix of creativity and accuracy

- **0.8 - 2.0:** Creative, varied
  - Good for: Writing, brainstorming
  - More unpredictable

### What are max_tokens?

**max_tokens** limits response length:
- 1 token ≈ 4 characters
- 500 tokens ≈ 375 words
- 1000 tokens ≈ 750 words
- 2000 tokens ≈ 1500 words

**Recommendations:**
- Quick answers: 500
- Normal chat: 1000
- Long explanations: 2000
- Code examples: 2000+

### Can I see the shortcut code?

**Yes!** Neptune is open-source:
1. Open Shortcuts app
2. Find Neptune
3. Tap ⋯ (three dots)
4. Select "Edit"
5. View all actions

You can:
- ✅ Modify anything
- ✅ Add features
- ✅ Create variations
- ✅ Share improvements

### How can I contribute?

We welcome contributions!

1. **Code contributions:**
   - Fork the repository
   - Make improvements
   - Submit pull request

2. **Documentation:**
   - Fix typos
   - Add examples
   - Translate to new languages

3. **Testing:**
   - Report bugs
   - Suggest features
   - Share feedback

Visit [GitHub](https://github.com/alicankiraz1/Siri-ChatGPT-4o-API-Shortcut) to contribute.

---

## Privacy & Security

### Is my data secure?

**Your conversations:**
- Sent to OpenAI servers
- Subject to [OpenAI Privacy Policy](https://openai.com/privacy)
- May be used for model improvement (you can opt-out)

**Your API key:**
- Stored only on your device
- Never shared with anyone except OpenAI
- You control access

### Does OpenAI store my conversations?

**Yes,** but:
- Used to improve services
- Subject to their data retention policy
- You can opt-out:
  1. Go to [Data Controls](https://platform.openai.com/account/data-controls)
  2. Disable "Use for model training"

### Can others see my API key?

**No,** unless:
- You share your shortcut
- You post screenshots
- Your device is compromised

**Protection tips:**
- Don't share shortcuts with API key
- Use device passcode/biometrics
- Regularly rotate API keys
- Monitor usage for anomalies

### Can I use Neptune for confidential work?

**Consider carefully:**

⚠️ **OpenAI's policy:**
- Data sent to their servers
- May be reviewed by humans
- Subject to their terms

✅ **For confidential data:**
- Use OpenAI's Business tier
- Check their compliance certifications
- Review privacy policy
- Consider on-premise alternatives

❌ **Avoid for:**
- Medical records (HIPAA)
- Financial data (PCI DSS)
- Trade secrets
- Personal identifiable information (PII)

### How can I delete my data?

**From OpenAI:**
1. Contact [OpenAI Support](https://help.openai.com/)
2. Request data deletion under GDPR/CCPA
3. They'll process within 30 days

**From your device:**
1. Delete Neptune shortcut
2. Delete API key from notes/passwords
3. Revoke key in OpenAI Platform

---

## Platform-Specific

### Why can't I install on Apple Watch directly?

Apple Watch doesn't support direct shortcut installation. Instead:
1. Install on iPhone first
2. Open Watch app
3. Enable in Shortcuts section
4. Syncs automatically

### Can I use Neptune on CarPlay?

**Yes, with Siri:**
- Activate Siri via steering wheel button
- Say "Summon the Force"
- Ask your question

**Safety note:** Only use while safely parked or with passenger interaction.

### Does it work with HomePod mini?

**Yes!** Same functionality as regular HomePod:
- Voice-only interaction
- Same commands
- Shared Apple ID required

### Can I use multiple API keys?

**Yes!** Create multiple shortcuts:
- Neptune Personal (your key)
- Neptune Work (company key)
- Neptune Family (shared key)

Each with different API key and configuration.

### Will this drain my battery?

**Minimal impact:**
- Network request: ~1% battery
- Similar to using Siri normally
- No background activity

**Tips to reduce:**
- Use WiFi instead of cellular
- Keep conversations shorter
- Close other apps

---

## Still Have Questions?

- 📖 [Setup Guide](./SETUP.md)
- 🔧 [Troubleshooting](./TROUBLESHOOTING.md)
- 💰 [Cost Calculator](./COST-CALCULATOR.md)
- 🐛 [Report Issue](https://github.com/alicankiraz1/Siri-ChatGPT-4o-API-Shortcut/issues)

---

[← Back to Main README](../README.md)
