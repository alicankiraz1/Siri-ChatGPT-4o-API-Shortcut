# 📖 Neptune Setup Guide

Complete step-by-step guide to set up Neptune on your Apple devices.

## Table of Contents

- [Before You Begin](#before-you-begin)
- [Getting Your OpenAI API Key](#getting-your-openai-api-key)
- [Installing Neptune](#installing-neptune)
- [Configuration](#configuration)
- [Testing Your Setup](#testing-your-setup)
- [Platform-Specific Instructions](#platform-specific-instructions)
- [Advanced Configuration](#advanced-configuration)

---

## Before You Begin

### Requirements

- **Device:** iPhone, iPad, Mac, Apple Watch, or HomePod
- **OS Version:**
  - iOS/iPadOS 15.0 or later
  - macOS 12.0 (Monterey) or later
  - watchOS 8.0 or later
- **Internet Connection:** Active and stable
- **OpenAI Account:** With API access and credits

### Important Notes

⚠️ **ChatGPT Plus ≠ API Access**
- Your ChatGPT Plus subscription does NOT work with this shortcut
- API access requires a separate OpenAI Platform account
- You must add credits to your OpenAI account (minimum $5)

💰 **Cost Considerations**
- API usage is pay-per-use
- Typical conversation costs: $0.01 - $0.05
- You have full control over spending limits
- See [Cost Calculator](./COST-CALCULATOR.md) for details

---

## Getting Your OpenAI API Key

### Step 1: Create OpenAI Platform Account

1. Visit [OpenAI Platform](https://platform.openai.com/)
2. Click "Sign Up" or "Log In"
3. Complete account verification

### Step 2: Add Credits

1. Go to [Billing Settings](https://platform.openai.com/account/billing)
2. Click "Add payment method"
3. Enter your payment details
4. Click "Add to credit balance"
5. Add credits (minimum $5 recommended)

💡 **Tip:** Set up usage limits to prevent unexpected charges:
- Settings → Billing → Usage limits

### Step 3: Generate API Key

1. Navigate to [API Keys](https://platform.openai.com/api-keys)
2. Click "Create new secret key"
3. Give it a name (e.g., "Neptune Siri")
4. **IMPORTANT:** Copy the key immediately
   - You won't be able to see it again!
   - Keep it secure and private
5. Click "Done"

### Step 4: Secure Your API Key

⚠️ **Security Best Practices:**

- ✅ **DO:**
  - Store it in a secure password manager
  - Keep it private
  - Use it only in trusted shortcuts
  - Regularly monitor usage

- ❌ **DON'T:**
  - Share it with anyone
  - Post it online or in screenshots
  - Store it in plain text files
  - Use it in untrusted apps

---

## Installing Neptune

### Method 1: Direct Download (Recommended)

#### On iPhone/iPad:

1. **Choose Your Language:**
   - [🇹🇷 Turkish Version](../shortcuts/v1.0/Hadi%20Güçlen.shortcut)
   - [🇬🇧 English Version](../shortcuts/v1.0/Summon%20the%20force.shortcut)

2. **Open the Link:**
   - Tap the link on your iOS device
   - Safari will open automatically

3. **Add Shortcut:**
   - Tap "Get Shortcut" button
   - Review the shortcut actions
   - Scroll down and tap "Add Shortcut"

4. **Allow Permissions:**
   - Tap "Allow" when prompted for permissions
   - Grant access to:
     - Network requests
     - Notifications (optional)

#### On Mac:

1. **Download:**
   - Click the shortcut link
   - File will download to your Downloads folder

2. **Open:**
   - Double-click the `.shortcut` file
   - Shortcuts app will open

3. **Import:**
   - Click "Add Shortcut"
   - Review permissions
   - Click "Done"

### Method 2: GitHub Repository

1. Visit the [GitHub Repository](https://github.com/alicankiraz1/Siri-ChatGPT-4o-API-Shortcut)
2. Navigate to `shortcuts/v1.0/`
3. Download your preferred language version
4. Follow the steps above to install

---

## Configuration

### Step 1: Open Shortcuts App

- **iOS/iPadOS:** Tap the Shortcuts app icon
- **Mac:** Open Shortcuts from Applications folder
- **Search:** Use Spotlight (⌘+Space) and type "Shortcuts"

### Step 2: Find Neptune Shortcut

1. Look for "Summon the Force" or "Hadi Güçlen"
2. You should see it in your shortcuts library

### Step 3: Edit the Shortcut

1. Tap or click the **⋯** (three dots) on the shortcut
2. Select "Edit"
3. Scroll through the actions

### Step 4: Add Your API Key

1. **Find the Text Field:**
   - Look for "Text" action
   - It should contain: `YOUR-API-KEY`

2. **Replace with Your Key:**
   - Tap/click the text field
   - Delete `YOUR-API-KEY`
   - Paste your actual OpenAI API key
   - Make sure there are no extra spaces!

3. **Example:**
   ```
   Before: YOUR-API-KEY
   After:  sk-proj-abcdefghijklmnopqrstuvwxyz123456789
   ```

### Step 5: Configure Model (Optional)

Find the "Dictionary" or "JSON" action and modify:

```json
{
  "model": "gpt-4o",           // Model to use
  "temperature": 0.7,          // Creativity level
  "max_tokens": 1000,          // Response length
  "top_p": 1.0,               // Sampling diversity
  "frequency_penalty": 0.0,    // Reduce repetition
  "presence_penalty": 0.0      // Encourage new topics
}
```

**Recommended Settings:**

| Use Case | Model | Temperature | Max Tokens |
|----------|-------|-------------|------------|
| General Chat | gpt-4o | 0.7 | 1000 |
| Code Assistant | gpt-4o | 0.3 | 2000 |
| Creative Writing | gpt-4o | 0.9 | 1500 |
| Technical Questions | gpt-4o | 0.2 | 1000 |
| Budget-Friendly | gpt-4o-mini | 0.7 | 800 |

### Step 6: Save Changes

1. Tap/click "Done" in the top-right corner
2. Your shortcut is now configured!

---

## Testing Your Setup

### Quick Test

1. **Activate Siri:**
   - Say: "Hey Siri"
   - Or press and hold the Home/Side button

2. **Launch Neptune:**
   - English: "Summon the Force"
   - Turkish: "Hadi Güçlen"

3. **Ask a Question:**
   - Try: "What is artificial intelligence?"
   - Neptune should respond within 3-5 seconds

4. **Continue Conversation:**
   - When asked "Any other questions?"
   - Say: "Yes"
   - Ask another question

### Expected Behavior

✅ **Success Indicators:**
- Siri activates and listens
- Response appears within 5 seconds
- Answer is relevant and coherent
- Prompt to continue conversation appears

❌ **Failure Indicators:**
- "Invalid API Key" error → Check your API key
- No response after 10 seconds → Check internet connection
- "Rate limit" error → Wait 30 seconds and try again
- Siri says "I didn't understand" → Check shortcut name

---

## Platform-Specific Instructions

### iPhone & iPad

**Adding to Home Screen:**
1. Open Shortcuts app
2. Long-press Neptune shortcut
3. Select "Details"
4. Tap "Add to Home Screen"
5. Customize icon and name
6. Tap "Add"

**Widget Access:**
1. Long-press home screen
2. Tap "+" in top-left
3. Search for "Shortcuts"
4. Select widget size
5. Add to home screen
6. Edit widget and select Neptune

**Siri Suggestions:**
- Neptune will appear in Siri Suggestions
- Use it frequently for easier access

### Mac

**Dock Access:**
1. Open Shortcuts app
2. Find Neptune shortcut
3. Drag to Dock
4. Click to launch anytime

**Menu Bar:**
1. Open Shortcuts app
2. Right-click Neptune
3. Select "Add to Menu Bar"
4. Access from ⌘ icon in menu bar

**Keyboard Shortcut:**
1. Open System Preferences
2. Go to Keyboard → Shortcuts
3. Select Services
4. Find Neptune
5. Assign keyboard shortcut (e.g., ⌘⌥N)

### Apple Watch

**Installation:**
1. Install on iPhone first
2. Open Watch app on iPhone
3. Scroll to Shortcuts
4. Enable for Apple Watch

**Usage:**
1. Raise wrist to wake
2. Say "Hey Siri, Summon the Force"
3. Speak your question
4. Listen to response

**Limitations:**
- Voice-only interaction
- Shorter responses recommended
- Requires iPhone nearby

### HomePod

**Setup:**
1. Ensure HomePod is on same Apple ID
2. Install Neptune on iPhone/iPad
3. Shortcuts sync automatically

**Usage:**
1. Say: "Hey Siri, Summon the Force"
2. Speak your question
3. Listen to response

**Best Practices:**
- Speak clearly
- Ask concise questions
- Use in quiet environment

---

## Advanced Configuration

### Customizing System Message

The system message defines AI personality:

```
You are a helpful, friendly AI assistant integrated with Siri.
Provide concise, accurate answers. Be conversational and warm.
If you don't know something, be honest about it.
```

**Examples:**

**Professional Assistant:**
```
You are a professional AI assistant. Provide formal,
detailed answers with citations when possible.
```

**Casual Friend:**
```
You are a casual, friendly AI buddy. Use informal language,
emojis occasionally, and keep things light and fun!
```

**Technical Expert:**
```
You are an expert software engineer. Provide technical,
detailed answers with code examples when relevant.
```

### Optimizing for Speed

**Faster Responses:**
- Use `gpt-4o-mini` model
- Reduce `max_tokens` to 500
- Set `temperature` to 0.3

**Better Quality:**
- Use `gpt-4o` model
- Increase `max_tokens` to 2000
- Set `temperature` to 0.7

### Managing Context

**Memory Length:**
- Store last 5-10 messages for context
- Balance between coherence and cost
- Clear context for new topics

**Implementation:**
1. Add variable to store messages
2. Append each Q&A pair
3. Send recent messages with new requests
4. Trim old messages when limit reached

### Multiple Profiles

Create different shortcuts for different purposes:

1. **Neptune Work** - Professional, technical
2. **Neptune Personal** - Casual, friendly
3. **Neptune Creative** - High creativity, artistic
4. **Neptune Code** - Programming focused

Each with customized:
- Model selection
- Temperature
- System message
- Max tokens

---

## Troubleshooting

Still having issues? Check our [Troubleshooting Guide](./TROUBLESHOOTING.md)

## Next Steps

- 📚 Read [FAQ](./FAQ.md) for common questions
- 💰 Review [Cost Calculator](./COST-CALCULATOR.md)
- 🔒 Understand [Privacy Policy](./PRIVACY.md)
- 💬 See [Example Conversations](../examples/sample-conversations.md)

---

**Need Help?**

- 🐛 [Report an Issue](https://github.com/alicankiraz1/Siri-ChatGPT-4o-API-Shortcut/issues)
- 💡 [Request a Feature](https://github.com/alicankiraz1/Siri-ChatGPT-4o-API-Shortcut/issues/new)

---

[← Back to Main README](../README.md)
