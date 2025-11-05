# 💰 Cost Calculator & Optimization Guide

Understanding and optimizing your Neptune API costs.

## Table of Contents

- [Pricing Overview](#pricing-overview)
- [How Costs Work](#how-costs-work)
- [Cost Calculator](#cost-calculator)
- [Real-World Examples](#real-world-examples)
- [Cost Optimization Strategies](#cost-optimization-strategies)
- [Monitoring Usage](#monitoring-usage)
- [Budget Planning](#budget-planning)

---

## Pricing Overview

### Current OpenAI Pricing (2024)

| Model | Input Cost | Output Cost | Speed | Quality |
|-------|------------|-------------|-------|---------|
| **GPT-4o** | $5.00/1M tokens | $15.00/1M tokens | Medium | Excellent |
| **GPT-4o-mini** | $0.150/1M tokens | $0.600/1M tokens | Fast | Very Good |
| **GPT-4-turbo** | $10.00/1M tokens | $30.00/1M tokens | Medium | Excellent |

### What's a Token?

Think of tokens as pieces of words:

```
Approximate conversions:
• 1 token ≈ 4 characters
• 1 token ≈ 0.75 words
• 100 tokens ≈ 75 words
• 1,000 tokens ≈ 750 words
```

**Examples:**
```
"Hello!" = 2 tokens
"How are you today?" = 5 tokens
"Explain quantum physics" = 4 tokens
A typical paragraph = 100-150 tokens
A full page of text = 300-400 tokens
```

### Input vs Output Tokens

- **Input:** Your question + conversation history + system message
- **Output:** AI's response

**Both count toward your bill!**

---

## How Costs Work

### Basic Formula

```
Total Cost = (Input Tokens × Input Rate) + (Output Tokens × Output Rate)
```

### Example Calculation

**Scenario:** Simple question with GPT-4o

```
Question: "What is artificial intelligence?" (5 tokens)
System message: "You are a helpful assistant." (6 tokens)
Total input: 11 tokens

Response: "Artificial intelligence is the simulation
of human intelligence processes by machines..." (50 tokens)
Total output: 50 tokens

Cost calculation:
Input:  11 tokens × $5.00/1M = $0.000055
Output: 50 tokens × $15.00/1M = $0.00075
Total:  $0.000805 (~$0.0008)
```

**Result:** Less than a tenth of a cent! 💚

---

## Cost Calculator

### Quick Reference Table

Based on GPT-4o pricing:

| Conversation Type | Tokens | Cost (GPT-4o) | Cost (GPT-4o-mini) |
|-------------------|--------|---------------|---------------------|
| Simple Q&A | 100 | $0.0015 | $0.00004 |
| Short conversation | 500 | $0.0075 | $0.0002 |
| Medium conversation | 1,500 | $0.0225 | $0.0007 |
| Long conversation | 3,000 | $0.045 | $0.0014 |
| Complex analysis | 5,000 | $0.075 | $0.0023 |
| Code generation | 8,000 | $0.12 | $0.0037 |

### Interactive Calculator

**Step 1:** Estimate your token usage

```
Average question: 50 tokens
Average response: 200 tokens
Total per exchange: 250 tokens
```

**Step 2:** Calculate daily usage

```
Exchanges per day: 10
Total tokens/day: 10 × 250 = 2,500 tokens
```

**Step 3:** Calculate monthly cost

```
Monthly tokens: 2,500 × 30 = 75,000 tokens

GPT-4o cost:
75,000 × ($5 + $15)/2 / 1,000,000 = $0.75/month

GPT-4o-mini cost:
75,000 × ($0.15 + $0.60)/2 / 1,000,000 = $0.028/month
```

### Your Custom Calculation

```
Fill in your estimates:

1. Questions per day: _______
2. Avg tokens per question: _______ (default: 50)
3. Avg tokens per response: _______ (default: 200)
4. Days per month: _______ (default: 30)

Total tokens = (#1 × (#2 + #3) × #4)

Monthly cost (GPT-4o):
Total tokens × $10/1M = $_______

Monthly cost (GPT-4o-mini):
Total tokens × $0.375/1M = $_______
```

---

## Real-World Examples

### Scenario 1: Casual User

**Usage:**
- 5 questions per day
- Simple queries
- Short responses (100-200 tokens)

**Monthly stats:**
- Total exchanges: 150
- Total tokens: ~37,500
- **GPT-4o cost: $0.38/month**
- **GPT-4o-mini cost: $0.014/month**

### Scenario 2: Regular User

**Usage:**
- 20 questions per day
- Mix of simple and complex
- Medium responses (200-400 tokens)

**Monthly stats:**
- Total exchanges: 600
- Total tokens: ~300,000
- **GPT-4o cost: $3.00/month**
- **GPT-4o-mini cost: $0.11/month**

### Scenario 3: Power User

**Usage:**
- 50 questions per day
- Complex questions
- Long responses with code (300-800 tokens)

**Monthly stats:**
- Total exchanges: 1,500
- Total tokens: ~1,500,000
- **GPT-4o cost: $15.00/month**
- **GPT-4o-mini cost: $0.56/month**

### Scenario 4: Developer/Professional

**Usage:**
- 100 questions per day
- Technical questions
- Code generation (500-1000 tokens)

**Monthly stats:**
- Total exchanges: 3,000
- Total tokens: ~4,500,000
- **GPT-4o cost: $45.00/month**
- **GPT-4o-mini cost: $1.69/month**

---

## Cost Optimization Strategies

### Strategy 1: Choose the Right Model

**GPT-4o-mini vs GPT-4o:**

| Task | Recommended | Savings |
|------|-------------|---------|
| General questions | GPT-4o-mini | 97% |
| Simple math | GPT-4o-mini | 97% |
| Basic translation | GPT-4o-mini | 97% |
| Code explanation | GPT-4o-mini | 97% |
| Complex reasoning | GPT-4o | - |
| Advanced coding | GPT-4o | - |
| Creative writing | Either | Varies |

**Implementation:**
```json
// For everyday use
"model": "gpt-4o-mini"

// For complex tasks, switch to
"model": "gpt-4o"
```

**Impact:** Can reduce costs by 95%+ 💰

### Strategy 2: Optimize Token Usage

#### A. Shorter Prompts

```
❌ Inefficient (150 tokens):
"I would like to kindly request your assistance in
understanding the fundamental concepts and principles
that underlie the fascinating field of machine learning,
if you would be so kind as to explain it to me."

✅ Efficient (10 tokens):
"Explain machine learning basics."
```

**Savings:** 93% fewer input tokens

#### B. Reduce max_tokens

```json
// Default (may generate 1000 tokens)
"max_tokens": 1000

// Optimized for concise answers (300 tokens max)
"max_tokens": 300
```

**Savings:** Up to 70% on output tokens

#### C. Clear Context Regularly

```
With context (10 exchanges stored):
Input per request: 50 + (250 × 10) = 2,550 tokens

Without context:
Input per request: 50 tokens

Savings: 98% on input tokens!
```

**Trade-off:** AI won't remember previous conversation

### Strategy 3: Strategic Context Management

**Keep only relevant history:**

```
❌ Store all messages:
[msg1, msg2, msg3, msg4, msg5, msg6, msg7, msg8, msg9, msg10]
Cost: High, growing over time

✅ Keep last 3 exchanges:
[msg8, msg9, msg10]
Cost: 70% reduction

✅ Summarize old context:
[summary, msg9, msg10]
Cost: 85% reduction
```

### Strategy 4: Batch Similar Questions

```
❌ Separate requests (inefficient):
Request 1: "What is Python?"
Request 2: "What is JavaScript?"
Request 3: "What is Ruby?"
Total: 3 API calls

✅ Batched request (efficient):
"Briefly explain Python, JavaScript, and Ruby."
Total: 1 API call
```

**Savings:** 67% reduction in overhead

### Strategy 5: Adjust Temperature

```json
// High creativity (more tokens, higher cost)
"temperature": 0.9

// Lower creativity (fewer tokens, lower cost)
"temperature": 0.3
```

Lower temperature often produces:
- Shorter responses
- More focused answers
- Consistent length

**Savings:** 10-20% on output tokens

### Strategy 6: Set Smart Limits

```json
{
  "model": "gpt-4o-mini",      // 97% cheaper
  "max_tokens": 500,           // Limit response
  "temperature": 0.5,          // Balanced
  "top_p": 0.9,               // Slightly focused
  "frequency_penalty": 0.5,   // Reduce repetition
  "presence_penalty": 0.3     // Encourage conciseness
}
```

**Combined savings:** Up to 98% vs. unoptimized settings!

---

## Monitoring Usage

### OpenAI Dashboard

**View Usage:**
1. Visit [OpenAI Usage](https://platform.openai.com/account/usage)
2. See daily/monthly breakdown
3. Filter by:
   - Date range
   - Model
   - API key
   - Cost

**Key metrics:**
- Total requests
- Total tokens
- Cost breakdown
- Trends over time

### Set Up Alerts

**Email Notifications:**

1. Go to [Usage Limits](https://platform.openai.com/account/billing/limits)
2. Set soft limit:
   ```
   Example: $5/month
   → Email when reached
   → API continues
   ```
3. Set hard limit:
   ```
   Example: $10/month
   → Email + API stops
   → Prevents overuse
   ```

**Recommended limits:**

| Usage Level | Soft Limit | Hard Limit |
|-------------|------------|------------|
| Casual | $2 | $5 |
| Regular | $5 | $10 |
| Power User | $20 | $50 |
| Professional | $50 | $100 |

### Track in Shortcut

**Add token counter:**

```
1. Parse API response
2. Get "usage" object
3. Extract "total_tokens"
4. Display or log it
5. Keep running total
```

**Example implementation:**
```
Get Dictionary Value: "usage" from API Response
Get Dictionary Value: "total_tokens" from Usage
Show Notification: "Tokens used: [Total Tokens]"
```

---

## Budget Planning

### Monthly Budget Examples

#### $5/month Budget

**Best for:**
- Casual users
- 1-2 questions/day
- Learning and exploring

**Recommended:**
- Use GPT-4o-mini exclusively
- Limit to 10 exchanges/day
- Set hard limit at $5
- Monitor weekly

**Expected usage:**
- ~400 exchanges/month
- ~100,000 tokens/month

#### $10/month Budget

**Best for:**
- Regular users
- 5-10 questions/day
- Daily assistance

**Recommended:**
- Primarily GPT-4o-mini
- GPT-4o for complex tasks
- Limit to 20 exchanges/day
- Set hard limit at $10

**Expected usage:**
- ~800 exchanges/month
- ~200,000 tokens/month

#### $25/month Budget

**Best for:**
- Power users
- 20-30 questions/day
- Professional use

**Recommended:**
- Mix of both models
- GPT-4o when needed
- Limit to 50 exchanges/day
- Set hard limit at $30

**Expected usage:**
- ~2,000 exchanges/month
- ~500,000 tokens/month

### Cost Comparison

**Neptune vs. ChatGPT Plus:**

| Feature | Neptune (API) | ChatGPT Plus |
|---------|---------------|--------------|
| **Base Cost** | Pay-per-use | $20/month |
| **Break-even** | ~200 GPT-4o exchanges | Unlimited |
| **Flexibility** | High | None |
| **Siri Integration** | ✅ Yes | ❌ No |
| **Customization** | ✅ Full | ❌ Limited |
| **Model Choice** | ✅ Any | ❌ Fixed |

**When API is cheaper:**
- Less than 200 exchanges/month
- Casual usage
- Flexible needs

**When ChatGPT Plus is cheaper:**
- Heavy daily use (50+ questions/day)
- Consistent usage
- Don't need Siri integration

---

## Cost Saving Tips Summary

### Quick Wins (Easy)

1. ✅ Switch to GPT-4o-mini → **Save 97%**
2. ✅ Reduce max_tokens to 500 → **Save 50%**
3. ✅ Clear context each session → **Save 30%**
4. ✅ Set usage alerts → **Prevent surprises**
5. ✅ Use concise prompts → **Save 20%**

### Advanced (More Effort)

6. ✅ Implement smart context management → **Save 60%**
7. ✅ Batch similar questions → **Save 40%**
8. ✅ Create different profiles per use case → **Save 30%**
9. ✅ Monitor and adjust weekly → **Optimize over time**
10. ✅ Use local processing when possible → **Save API calls**

### Maximum Savings Configuration

```json
{
  "model": "gpt-4o-mini",
  "temperature": 0.3,
  "max_tokens": 300,
  "top_p": 0.9,
  "frequency_penalty": 0.5,
  "presence_penalty": 0.3
}
```

**Plus:**
- Short, focused questions
- No conversation history
- Set $5 hard limit
- Monitor weekly

**Result:** ~$0.50-2/month for regular use! 🎉

---

## Frequently Asked Questions

### Q: Will I be charged if I don't use it?

**A:** No! API costs are 100% usage-based. If you don't use it, you pay nothing.

### Q: What happens if I run out of credits?

**A:** API calls will fail with an error. Add more credits to continue.

### Q: Can costs spike unexpectedly?

**A:** Only if:
- No usage limits set
- Shortcut has infinite loop (bug)
- API key is compromised

**Prevention:** Set hard limits!

### Q: Is there a free tier?

**A:** OpenAI sometimes offers:
- Free trial credits (new accounts)
- Promotional credits
- Check [OpenAI website](https://openai.com/) for current offers

### Q: How accurate is the calculator?

**A:** Estimates are close (±20%). Actual costs depend on:
- Exact question length
- Response complexity
- Conversation context
- Model behavior

---

## Resources

- 📊 [OpenAI Pricing](https://openai.com/api/pricing/)
- 📈 [Usage Dashboard](https://platform.openai.com/account/usage)
- 💳 [Billing Settings](https://platform.openai.com/account/billing)
- 🔔 [Set Limits](https://platform.openai.com/account/billing/limits)

---

**Pro Tip:** Start with GPT-4o-mini and a $5 budget. Monitor usage for a week, then adjust based on your needs. You can always upgrade! 🚀

---

[← Back to Main README](../README.md)
