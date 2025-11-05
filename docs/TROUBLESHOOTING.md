# 🔧 Troubleshooting Guide

Solutions to common issues with Neptune.

## Table of Contents

- [Quick Diagnostics](#quick-diagnostics)
- [API Key Issues](#api-key-issues)
- [Connection Problems](#connection-problems)
- [Response Issues](#response-issues)
- [Siri Integration Problems](#siri-integration-problems)
- [Installation Issues](#installation-issues)
- [Performance Problems](#performance-problems)
- [Platform-Specific Issues](#platform-specific-issues)
- [Advanced Debugging](#advanced-debugging)

---

## Quick Diagnostics

Before diving into specific issues, try these quick fixes:

### 1. Basic Checklist

- [ ] Internet connection is active
- [ ] API key is correctly entered
- [ ] OpenAI account has credits
- [ ] Shortcuts app has network permissions
- [ ] Device is updated to latest OS

### 2. Quick Restart

```
1. Close Shortcuts app completely
2. Restart your device
3. Open Shortcuts app
4. Try Neptune again
```

### 3. Verify API Key

```
1. Go to platform.openai.com
2. Check API keys section
3. Verify key status is "Active"
4. Check usage and billing
5. Ensure credits are available
```

### 4. Test with Simple Question

Instead of complex queries, try:
- "What is 2+2?"
- "Say hello"

If this works, issue may be with question complexity.

---

## API Key Issues

### Error: "Invalid API Key"

**Symptoms:**
- Neptune responds with "Invalid API Key"
- Immediate failure after launch
- No response from OpenAI

**Solutions:**

#### Solution 1: Verify API Key Format
```
✅ Correct: sk-proj-abcdefg123456789...
❌ Wrong:   YOUR-API-KEY
❌ Wrong:   sk-abcd... (old format)
❌ Wrong:   "sk-proj-..." (with quotes)
❌ Wrong:   sk-proj-abc... def (with spaces)
```

#### Solution 2: Regenerate API Key
1. Go to [OpenAI API Keys](https://platform.openai.com/api-keys)
2. Click on your key name
3. Click "Delete" (or create new)
4. Click "Create new secret key"
5. Copy the new key
6. Update in Neptune shortcut

#### Solution 3: Check Account Status
1. Visit [OpenAI Account](https://platform.openai.com/account)
2. Verify email is confirmed
3. Check account is in good standing
4. No outstanding invoices

#### Solution 4: Billing Setup
1. Go to [Billing](https://platform.openai.com/account/billing)
2. Add payment method
3. Add at least $5 in credits
4. Wait 5 minutes for processing

### Error: "Insufficient Credits"

**Symptoms:**
- API key works initially
- Then starts failing
- Error mentions billing or quota

**Solutions:**

1. **Add Credits:**
   - Go to [Billing](https://platform.openai.com/account/billing)
   - Click "Add to credit balance"
   - Add $5-$20
   - Wait for confirmation

2. **Check Usage:**
   - Visit [Usage](https://platform.openai.com/account/usage)
   - Review recent activity
   - See what consumed credits

3. **Set Alerts:**
   - [Usage Limits](https://platform.openai.com/account/billing/limits)
   - Set soft limit for notifications
   - Set hard limit for safety

### Error: "API Key Revoked"

**Cause:** Key was deleted or revoked

**Solution:**
1. Create new API key
2. Update in Neptune shortcut
3. Delete old key from OpenAI dashboard

---

## Connection Problems

### Error: "Network Connection Failed"

**Symptoms:**
- "Could not connect to server"
- Timeout errors
- Long delays then failure

**Solutions:**

#### Check 1: Internet Connection
```
Test on device:
1. Open Safari
2. Visit google.com
3. If fails → WiFi/cellular issue
4. If works → Continue to Check 2
```

#### Check 2: Network Permissions
```
iOS/iPadOS:
1. Settings → Privacy → Local Network
2. Find Shortcuts app
3. Enable if disabled

Settings → Cellular
1. Find Shortcuts app
2. Enable cellular data
```

#### Check 3: VPN/Firewall
```
If using VPN:
1. Disable temporarily
2. Try Neptune again
3. If works → VPN blocking OpenAI

If on corporate network:
- May block OpenAI domains
- Try personal hotspot
- Contact IT department
```

#### Check 4: DNS Issues
```
Change DNS to:
- Google: 8.8.8.8, 8.8.4.4
- Cloudflare: 1.1.1.1, 1.0.0.1

iOS: Settings → WiFi → Configure DNS
Mac: System Preferences → Network → Advanced → DNS
```

### Error: "Request Timeout"

**Symptoms:**
- Long wait (30+ seconds)
- Eventually fails
- Works intermittently

**Solutions:**

1. **Reduce Response Length:**
   ```json
   "max_tokens": 500  // Down from 1000+
   ```

2. **Switch to Faster Model:**
   ```json
   "model": "gpt-4o-mini"  // Faster than gpt-4o
   ```

3. **Check OpenAI Status:**
   - Visit [status.openai.com](https://status.openai.com)
   - See if service is degraded
   - Wait if ongoing incident

4. **Retry Mechanism:**
   - Wait 30 seconds
   - Try again
   - If persists, check network

---

## Response Issues

### Issue: No Response / Blank Response

**Symptoms:**
- Neptune activates
- No error message
- No response appears

**Solutions:**

#### Debug 1: Check Shortcut Actions
```
1. Edit Neptune shortcut
2. Find "Get Contents of URL" action
3. Tap to see if it's enabled
4. Check "Show More" options
5. Ensure Method is POST
```

#### Debug 2: Verify JSON Format
```
Shortcut should have:
{
  "model": "gpt-4o",
  "messages": [...],
  "temperature": 0.7,
  "max_tokens": 1000
}

Common errors:
- Missing commas
- Extra commas at end
- Wrong quotes (" vs ')
- Missing brackets
```

#### Debug 3: Check Response Parsing
```
1. Find "Get Dictionary Value" action
2. Verify key is "choices"
3. Then "message"
4. Then "content"

Full path: choices[0].message.content
```

### Issue: Garbled or Incomplete Responses

**Symptoms:**
- Response cuts off mid-sentence
- Strange characters
- Formatting broken

**Solutions:**

1. **Increase max_tokens:**
   ```json
   "max_tokens": 2000  // Up from 1000
   ```

2. **Check Encoding:**
   - Ensure UTF-8 encoding in shortcut
   - May need to add "Encoding" parameter

3. **Simplify Question:**
   - Break into smaller parts
   - Ask one thing at a time

### Issue: Wrong Language Response

**Symptoms:**
- Ask in Turkish, get English
- Ask in English, get Turkish
- Mixed languages

**Solutions:**

1. **Specify in System Message:**
   ```
   You are a helpful assistant. Always respond in Turkish.
   ```

2. **Specify in Question:**
   ```
   "Please answer in Turkish: [your question]"
   ```

3. **Check Model:**
   - GPT-4o supports 50+ languages
   - Should auto-detect
   - May need explicit instruction

### Issue: Inappropriate or Strange Responses

**Symptoms:**
- Responses don't make sense
- Too creative or off-topic
- Hallucinations (making up facts)

**Solutions:**

1. **Lower Temperature:**
   ```json
   "temperature": 0.3  // Down from 0.7-1.0
   ```

2. **Adjust System Message:**
   ```
   You are a helpful, accurate assistant.
   Only provide factual information.
   If you don't know, say "I don't know."
   ```

3. **More Specific Prompts:**
   ```
   ❌ "Tell me about computers"
   ✅ "Explain how computer CPUs work in simple terms"
   ```

---

## Siri Integration Problems

### Issue: Siri Doesn't Recognize Command

**Symptoms:**
- "I didn't get that"
- "I don't understand"
- Opens web search instead

**Solutions:**

#### Fix 1: Check Shortcut Name
```
1. Open Shortcuts app
2. Find Neptune
3. Long-press and select "Rename"
4. Try simpler name: "Neptune" or "AI"
5. Say: "Hey Siri, Neptune"
```

#### Fix 2: Add to Siri
```
1. Edit shortcut
2. Tap (i) icon
3. Tap "Add to Siri"
4. Record custom phrase
5. Tap "Done"
6. Try custom phrase
```

#### Fix 3: Language Settings
```
iOS: Settings → Siri & Search
- Check Siri Language matches shortcut
- If Turkish shortcut, Siri should be Turkish
- Or use English phrase with Turkish shortcut
```

### Issue: Siri Activates Wrong Shortcut

**Symptoms:**
- Different shortcut runs
- Wrong app opens

**Solutions:**

1. **Unique Name:**
   - Avoid common words
   - Make it distinctive
   - Examples: "AskNeptune", "TalkToAI"

2. **Remove Similar Shortcuts:**
   - Check for duplicates
   - Delete unused versions
   - Keep only one active

### Issue: Continuous Conversation Doesn't Work

**Symptoms:**
- Neptune ends after first question
- Doesn't ask "Any other questions?"
- Can't continue chat

**Solutions:**

#### Check Loop Logic
```
Shortcut should have:
1. Repeat loop
2. "Ask for Input" action
3. Condition: If contains "yes" or "evet"
4. If yes → Continue loop
5. If no → End shortcut
```

#### Verify Variables
```
Ensure conversation history is stored:
- Set variable: conversationHistory
- Append to it each turn
- Pass to API each time
```

---

## Installation Issues

### Issue: "Can't Open Shortcut"

**Symptoms:**
- Shortcut file won't open
- "Unable to import"
- File appears corrupted

**Solutions:**

1. **Re-download:**
   - Clear browser cache
   - Download again
   - Try different browser

2. **Check File Extension:**
   - Should be `.shortcut`
   - Not `.shortcut.zip`
   - Not `.txt`

3. **Direct Install:**
   - Open link on iOS device directly
   - Don't download to computer first
   - Use Safari (not Chrome)

### Issue: "Untrusted Shortcut"

**Symptoms:**
- Can't add shortcut
- Security warning
- "Allow Untrusted Shortcuts" disabled

**Solutions:**

#### Enable Untrusted Shortcuts
```
iOS 15+:
1. Settings → Shortcuts
2. Enable "Allow Untrusted Shortcuts"
3. Enter device passcode
4. Accept warning
5. Try installing again

Note: Only enable for trusted shortcuts!
```

### Issue: Shortcut Installs but Doesn't Appear

**Symptoms:**
- Says "Added successfully"
- Not in library
- Can't find it

**Solutions:**

1. **Search for It:**
   - Pull down in Shortcuts app
   - Type shortcut name
   - May be in a folder

2. **Check Gallery vs My Shortcuts:**
   - Tap "My Shortcuts" tab
   - Should appear there
   - Not in Gallery

3. **Reinstall:**
   - Delete if found
   - Reinstall from link
   - Restart Shortcuts app

---

## Performance Problems

### Issue: Very Slow Responses

**Symptoms:**
- 20+ second wait times
- Frequent timeouts
- Inconsistent speed

**Optimization Steps:**

#### 1. Switch Model
```json
"model": "gpt-4o-mini"  // 3-5x faster
```

#### 2. Reduce Token Limits
```json
"max_tokens": 500  // Faster response
```

#### 3. Lower Temperature
```json
"temperature": 0.3  // Less processing
```

#### 4. Remove Context
```
If storing conversation history:
- Limit to last 5 messages
- Or don't store at all
- Reduces request size
```

### Issue: High Data Usage

**Symptoms:**
- Cellular data consumed quickly
- Slow on cellular
- Data warnings

**Solutions:**

1. **Use WiFi:**
   - Switch to WiFi when available
   - Disable cellular for Shortcuts app

2. **Shorter Conversations:**
   - Ask concise questions
   - Reduce max_tokens
   - Clear context frequently

3. **Monitor Usage:**
   - iOS: Settings → Cellular → Shortcuts
   - See data used
   - Reset statistics to track

### Issue: Battery Drain

**Symptoms:**
- Battery depletes quickly
- Device gets warm
- Battery health impacted

**Solutions:**

1. **Normal Usage:**
   - Neptune uses minimal battery
   - ~1% per conversation
   - Similar to normal Siri

2. **If Excessive:**
   - Check for shortcut loops
   - Ensure it ends properly
   - Verify no background activity

3. **Optimization:**
   - Use WiFi (less power than cellular)
   - Lower screen brightness
   - Close other apps

---

## Platform-Specific Issues

### iPhone/iPad Issues

#### Issue: Shortcut Keeps Opening App
```
Solution:
1. Edit shortcut
2. Find "Open App" action
3. Delete it
4. Save changes
```

#### Issue: Notifications Not Working
```
iOS: Settings → Notifications → Shortcuts
- Enable "Allow Notifications"
- Choose alert style
- Enable sounds if desired
```

### Mac Issues

#### Issue: Siri Doesn't Work on Mac
```
Check:
1. System Preferences → Siri
2. Enable "Listen for 'Hey Siri'"
3. Or enable "Press Fn/Button for Siri"
4. Check microphone permissions
```

#### Issue: Shortcut in Menu Bar Grayed Out
```
1. Open Shortcuts app
2. Right-click Neptune
3. Select "Add to Menu Bar" again
4. Restart Shortcuts app
```

### Apple Watch Issues

#### Issue: Not Syncing to Watch
```
1. iPhone: Open Watch app
2. Scroll to Shortcuts
3. Ensure it's enabled
4. Toggle off and on
5. Wait 5 minutes for sync
```

#### Issue: Voice Input Not Working
```
1. Watch near iPhone
2. Check Bluetooth connection
3. Raise wrist to activate
4. Speak clearly
5. Check Watch microphone
```

### HomePod Issues

#### Issue: Siri Says "You Need to Continue on iPhone"
```
Cause: Shortcut has visual elements

Solution:
1. Edit shortcut
2. Remove "Show Result" actions
3. Remove any UI actions
4. Keep only voice/audio actions
5. Test again
```

---

## Advanced Debugging

### Enable Detailed Logging

Add notification actions to see what's happening:

```
1. Edit Neptune shortcut
2. Add "Show Notification" actions at key points:
   - After getting API response
   - After parsing JSON
   - Before sending to OpenAI

Example:
Show Notification: "API Response: [Variable]"
```

### Test API Manually

Verify API works outside shortcut:

```bash
curl https://api.openai.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR-API-KEY" \
  -d '{
    "model": "gpt-4o",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

Expected response:
```json
{
  "choices": [
    {
      "message": {
        "content": "Hello! How can I help you?"
      }
    }
  ]
}
```

### Check OpenAI API Status

Visit monitoring sites:
- [OpenAI Status](https://status.openai.com)
- [DownDetector OpenAI](https://downdetector.com/status/openai/)

### Export and Inspect Shortcut

```
1. Open Shortcuts app
2. Long-press Neptune
3. Select "Share"
4. Choose "Save to Files"
5. Send to computer
6. Rename to .zip
7. Extract and inspect plist
```

### Common API Error Codes

| Code | Meaning | Solution |
|------|---------|----------|
| 401 | Invalid API key | Check key |
| 429 | Rate limit | Wait 30s |
| 500 | Server error | Retry later |
| 503 | Overloaded | Try again |
| 400 | Bad request | Check JSON |

---

## Reset to Default

If nothing works, start fresh:

### Clean Reinstall Steps

```
1. Delete Neptune shortcut completely
2. Restart device
3. Re-download from GitHub
4. Install fresh copy
5. Configure API key
6. Test with simple question
```

### Factory Settings for Shortcut

Reset all parameters to defaults:

```json
{
  "model": "gpt-4o",
  "temperature": 0.7,
  "max_tokens": 1000,
  "top_p": 1.0,
  "frequency_penalty": 0.0,
  "presence_penalty": 0.0
}
```

---

## Still Need Help?

If none of these solutions work:

### 1. Check Documentation
- 📖 [Setup Guide](./SETUP.md)
- ❓ [FAQ](./FAQ.md)
- 💰 [Cost Calculator](./COST-CALCULATOR.md)

### 2. Report an Issue

Visit [GitHub Issues](https://github.com/alicankiraz1/Siri-ChatGPT-4o-API-Shortcut/issues) with:

**Include:**
- Device model and OS version
- Detailed error message
- Steps to reproduce
- Screenshots (hide API key!)
- What you've tried

**Example:**
```
Device: iPhone 13, iOS 17.0
Issue: Getting "Invalid API Key" error
Steps:
1. Installed shortcut
2. Added API key sk-proj-xxx
3. Said "Hey Siri, Summon the Force"
4. Error appears

Tried:
- Regenerated API key
- Added credits
- Restarted device
```

### 3. Community Help

- 💬 GitHub Discussions
- 🌟 Star the repo to stay updated
- 🔄 Check for updates

---

**Remember:** Most issues are API key or billing related. Double-check those first!

---

[← Back to Main README](../README.md)
