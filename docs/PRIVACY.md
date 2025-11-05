# 🔒 Privacy & Security Policy

Understanding how your data is handled with Neptune.

## Table of Contents

- [Overview](#overview)
- [Data Collection](#data-collection)
- [Data Storage](#data-storage)
- [Data Sharing](#data-sharing)
- [OpenAI's Policies](#openais-policies)
- [Security Best Practices](#security-best-practices)
- [Your Rights](#your-rights)
- [Recommendations](#recommendations)

---

## Overview

Neptune is an open-source Apple Shortcut that connects Siri to OpenAI's API. Understanding how your data flows through this system is important for making informed decisions about its use.

### Key Points

✅ **What Neptune Does:**
- Sends your questions to OpenAI
- Receives and displays responses
- Stores API key locally on your device

❌ **What Neptune Doesn't Do:**
- Store your conversations
- Share data with third parties
- Track your usage
- Collect analytics
- Access your personal information

---

## Data Collection

### What Data is Collected?

| Data Type | Collected? | Where? | Purpose |
|-----------|------------|--------|---------|
| Voice Commands | ✅ Yes | Apple Servers | Siri processing |
| Questions/Prompts | ✅ Yes | OpenAI Servers | Generate responses |
| AI Responses | ✅ Yes | OpenAI Servers | Service delivery |
| API Key | ✅ Yes | Your Device Only | Authentication |
| Usage Metrics | ✅ Yes | OpenAI Dashboard | Billing/monitoring |
| Personal Info | ❌ No | N/A | N/A |
| Device Info | ❌ No | N/A | N/A |
| Location | ❌ No | N/A | N/A |

### Data Flow Diagram

```
You → Siri (Apple) → Neptune Shortcut (Your Device) → OpenAI API → Response → You
     └─ Voice Processing     └─ Stores API key          └─ Processes & stores
```

---

## Data Storage

### On Your Device

**Stored Locally:**
- ✅ Neptune shortcut file
- ✅ Your OpenAI API key
- ✅ Shortcut configuration/settings

**Storage Location:**
- iOS/iPadOS: Shortcuts app database
- Mac: ~/Library/Shortcuts/
- Encrypted with device encryption

**Access:**
- Only you can access
- Protected by device passcode/biometrics
- Backed up with iCloud (if enabled)

### On Apple Servers (Siri)

**What Apple Collects:**
- Voice commands to activate Siri
- Command transcriptions
- Device information
- Usage statistics

**Apple's Policies:**
- Subject to [Apple Privacy Policy](https://www.apple.com/legal/privacy/)
- Can be limited in Settings → Siri & Search
- Option to delete Siri history

### On OpenAI Servers

**What OpenAI Stores:**
- Your questions/prompts
- Generated responses
- Timestamps
- Model used
- Token counts

**Retention Period:**
- Default: 30 days
- After: May be retained for service improvement
- Business/Enterprise: Different policies

**OpenAI's Policies:**
- Subject to [OpenAI Privacy Policy](https://openai.com/privacy/)
- Subject to [OpenAI Terms of Service](https://openai.com/terms/)

---

## Data Sharing

### Who Has Access to Your Data?

#### 1. You
- ✅ Full access to everything
- ✅ Can view usage in OpenAI dashboard
- ✅ Can request data deletion

#### 2. Apple
- ✅ Siri voice data (if Siri enabled)
- ❌ Not your OpenAI conversations
- ✅ Can disable in Settings

#### 3. OpenAI
- ✅ All prompts and responses
- ✅ Usage metadata
- ❌ Not your API key (one-way authentication)
- May access for:
  - Service improvement
  - Abuse prevention
  - Legal compliance

#### 4. Third Parties
- ❌ None (unless OpenAI shares per their policy)
- ❌ Neptune doesn't share with anyone

### When Data May Be Shared

**OpenAI may share data:**
- With affiliates and service providers
- For legal compliance (court orders, etc.)
- In anonymized/aggregated form for research
- If you opt-in to data sharing programs

**You can opt-out:**
1. Visit [OpenAI Data Controls](https://platform.openai.com/account/data-controls)
2. Disable "Use for Model Training"
3. Requests take ~30 days to process

---

## OpenAI's Policies

### Data Usage by OpenAI

**API Data (Default):**
- ✅ Stored for 30 days
- ✅ Used for abuse/misuse monitoring
- ❌ NOT used for training by default
- After 30 days: Deleted or anonymized

**Can Opt In:**
- Explicitly allow training use
- Help improve models
- No compensation

**Can Opt Out:**
- Further limit data usage
- Request zero retention (Enterprise only)

### Compliance & Certifications

**OpenAI complies with:**
- GDPR (European Union)
- CCPA (California)
- SOC 2 Type II
- Privacy Shield (US-EU data transfers)

**For sensitive data:**
- Consider [OpenAI Business](https://openai.com/business)
- Zero data retention options
- Additional security features
- Compliance assistance

---

## Security Best Practices

### Protecting Your API Key

**DO:**
- ✅ Keep it secret and private
- ✅ Store in password manager
- ✅ Use strong device passcode
- ✅ Enable Find My iPhone
- ✅ Regularly rotate keys (monthly/quarterly)
- ✅ Set usage limits
- ✅ Monitor for unusual activity

**DON'T:**
- ❌ Share with anyone
- ❌ Post in screenshots online
- ❌ Save in plain text files
- ❌ Store in cloud notes unencrypted
- ❌ Use on public/shared devices
- ❌ Share shortcuts with API key embedded

### If API Key is Compromised

**Immediate Actions:**

1. **Revoke Key:**
   - Go to [OpenAI API Keys](https://platform.openai.com/api-keys)
   - Delete compromised key
   - Generate new one

2. **Check Usage:**
   - Visit [Usage Dashboard](https://platform.openai.com/account/usage)
   - Look for unusual activity
   - Note time of compromise

3. **Update Shortcut:**
   - Edit Neptune shortcut
   - Replace with new API key
   - Test to confirm working

4. **Report if Fraudulent:**
   - Contact [OpenAI Support](https://help.openai.com/)
   - Report unauthorized usage
   - Request investigation

5. **Review Billing:**
   - Check for unexpected charges
   - Dispute if applicable
   - Set stricter limits

### Device Security

**iOS/iPadOS/Mac:**
```
✅ Use strong passcode (6+ digits)
✅ Enable Face ID / Touch ID
✅ Enable "Erase Data after 10 attempts"
✅ Keep OS updated
✅ Use encrypted backups
✅ Enable Find My
```

**Shortcuts App Permissions:**
```
Review: Settings → Privacy
- Network access (required)
- Siri (required)
- Others (minimize as needed)
```

### Network Security

**Safe Networks:**
- ✅ Home WiFi (password-protected)
- ✅ Personal cellular data
- ✅ Trusted VPN

**Risky Networks:**
- ⚠️ Public WiFi (coffee shops, airports)
- ⚠️ Workplace networks (may monitor traffic)
- ⚠️ Hotel WiFi
- ⚠️ Free hotspots

**Protection on Public WiFi:**
- Use VPN (encrypts traffic)
- Use cellular when possible
- Avoid sensitive queries

---

## Your Rights

### Data Access Rights

**You have the right to:**

1. **Access Your Data:**
   - Request copy from OpenAI
   - View usage in dashboard
   - Export conversation logs (if stored)

2. **Delete Your Data:**
   - Request deletion from OpenAI
   - Under GDPR/CCPA
   - Usually processed in 30 days

3. **Opt-Out:**
   - Disable training data usage
   - Limit data collection
   - Control sharing preferences

4. **Portability:**
   - Export your data
   - In machine-readable format
   - Transfer to another service

### How to Exercise Rights

**Access Your Data:**
```
1. Contact OpenAI Support
2. Request "Data Subject Access Request"
3. Verify your identity
4. Receive data within 30 days
```

**Delete Your Data:**
```
1. Visit OpenAI Platform
2. Settings → Data Controls
3. Request deletion
4. Confirm via email
5. Processed within 30 days
```

**Stop Using Service:**
```
1. Delete Neptune shortcut
2. Revoke API key on OpenAI
3. Request data deletion
4. Stop all API calls
```

---

## Recommendations

### For General Users

✅ **Safe to use for:**
- General knowledge questions
- Learning and education
- Creative writing
- Coding practice
- Language translation
- Casual conversation

⚠️ **Use with caution for:**
- Work-related information
- Personal opinions
- Financial planning
- Medical questions (not advice)

❌ **Avoid sharing:**
- Passwords or credentials
- Credit card numbers
- Social security numbers
- Medical records
- Trade secrets
- Confidential business information
- Others' personal information

### For Professional Use

**If using for work:**

1. **Check Company Policy:**
   - IT security policies
   - Data handling guidelines
   - Approved tools list
   - Get written approval if needed

2. **Consider Enterprise Options:**
   - [OpenAI Business](https://openai.com/business)
   - Zero data retention
   - Custom terms
   - Dedicated support

3. **Anonymize Data:**
   - Remove names, dates, IDs
   - Use placeholders
   - Generalize specifics

4. **Limit Scope:**
   - Only non-confidential work
   - Public information
   - Educational purposes

### For Sensitive Applications

**Healthcare:**
- ❌ Don't share patient information
- ❌ Don't use for medical decisions
- ✅ General medical education only
- Consider HIPAA-compliant alternatives

**Legal:**
- ❌ Don't share client information
- ❌ Don't rely for legal advice
- ✅ General legal concepts only
- Consult with compliance team

**Finance:**
- ❌ Don't share account numbers
- ❌ Don't share trading strategies
- ✅ General financial education only
- Consider financial data security

---

## Neptune-Specific Privacy

### What Neptune Collects

**Neptune itself collects NOTHING.**

As an open-source Apple Shortcut:
- No analytics code
- No tracking pixels
- No external servers
- No telemetry
- No crash reports
- No usage statistics

**You can verify:**
1. Open Shortcuts app
2. Edit Neptune
3. Review all actions
4. See exactly what it does
5. No hidden code

### Modifying for Enhanced Privacy

**Maximum Privacy Configuration:**

```
1. Use on-device only (no cloud backup)
2. Disable Siri history:
   Settings → Siri & Search → Siri & Dictation History
   → Delete Siri & Dictation History

3. Opt out of OpenAI training:
   platform.openai.com → Data Controls
   → Disable "Use for training"

4. Use separate API key for Neptune:
   Create dedicated key
   Easier to monitor/revoke

5. Clear conversations:
   Don't store conversation history
   Each question is independent

6. Use VPN:
   Hide your IP from OpenAI
   Add extra encryption layer
```

---

## Children's Privacy

**Age Restrictions:**
- Neptune: No age verification
- OpenAI: Must be 18+ (or 13+ with parental consent)
- Siri: Follows Apple's age requirements

**For Parents:**

⚠️ **Considerations:**
- Conversations stored by OpenAI
- May encounter inappropriate responses
- No content filtering in Neptune
- Costs can accumulate

**Recommendations:**
- Supervise children's use
- Set strict usage limits ($5 hard cap)
- Review OpenAI's policies
- Consider parental control apps
- Monitor conversation topics

---

## Updates to This Policy

This privacy documentation may be updated to reflect:
- Changes in OpenAI policies
- Changes in Apple policies
- New Neptune features
- Regulatory requirements
- Best practice updates

**Check for updates:**
- Visit GitHub repository
- Review commits to PRIVACY.md
- Subscribe to repository updates

**Current version:** 2.0 (November 2024)

---

## Questions & Contact

**For Neptune-specific questions:**
- 🐛 [GitHub Issues](https://github.com/alicankiraz1/Siri-ChatGPT-4o-API-Shortcut/issues)
- 📧 [Contact maintainers]

**For OpenAI privacy questions:**
- 📧 [privacy@openai.com](mailto:privacy@openai.com)
- 🌐 [OpenAI Privacy Policy](https://openai.com/privacy/)

**For Apple privacy questions:**
- 🌐 [Apple Privacy Policy](https://www.apple.com/legal/privacy/)
- 📧 [Apple Privacy Contact](https://www.apple.com/legal/privacy/contact/)

---

## Summary

**Quick Privacy Overview:**

| Aspect | Status | Details |
|--------|--------|---------|
| **Neptune Tracking** | ✅ None | Open-source, no analytics |
| **API Key Storage** | ✅ Local | Only on your device |
| **Conversations** | ⚠️ Stored | By OpenAI for 30+ days |
| **Training Data** | ⚠️ Optional | Can opt-out |
| **Third-Party Sharing** | ⚠️ Limited | Per OpenAI policy |
| **Your Control** | ✅ High | Delete, opt-out, control usage |
| **Transparency** | ✅ Full | Open source, auditable |

**Bottom line:** Neptune itself is maximally private. Your data exposure is determined by:
1. Apple's Siri policies
2. OpenAI's API policies
3. Your configuration choices

---

**Remember:** You're in control. Review policies, configure for your comfort level, and use responsibly. 🔒

---

[← Back to Main README](../README.md)
