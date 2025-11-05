# ⚙️ GPT-4o Configuration Guide

Complete guide to configuring and optimizing GPT-4o for Neptune.

## Table of Contents

- [Model Overview](#model-overview)
- [Configuration Parameters](#configuration-parameters)
- [Optimization Strategies](#optimization-strategies)
- [Use Case Configurations](#use-case-configurations)
- [Advanced Settings](#advanced-settings)
- [Performance Tuning](#performance-tuning)
- [API Best Practices](#api-best-practices)

---

## Model Overview

### Available Models

| Model | Context Window | Strengths | Cost |
|-------|----------------|-----------|------|
| **gpt-4o** | 128K tokens | Complex reasoning, coding, analysis | $5/$15 per 1M tokens |
| **gpt-4o-mini** | 128K tokens | Fast, efficient, general tasks | $0.15/$0.60 per 1M tokens |
| **gpt-4-turbo** | 128K tokens | Balanced performance | $10/$30 per 1M tokens |

### When to Use Each Model

**GPT-4o:**
- ✅ Complex problem-solving
- ✅ Advanced code generation
- ✅ Deep analysis and research
- ✅ Creative writing requiring nuance
- ✅ Multi-step reasoning

**GPT-4o-mini:**
- ✅ General conversation
- ✅ Simple questions
- ✅ Quick translations
- ✅ Text summaries
- ✅ Basic coding tasks
- ✅ Daily assistance

**Recommendation:** Start with gpt-4o-mini, upgrade to gpt-4o when needed.

---

## Configuration Parameters

### Basic Configuration

```json
{
  "model": "gpt-4o",
  "messages": [
    {
      "role": "system",
      "content": "You are a helpful assistant."
    },
    {
      "role": "user",
      "content": "Your question here"
    }
  ],
  "temperature": 0.7,
  "max_tokens": 1000,
  "top_p": 1.0,
  "frequency_penalty": 0.0,
  "presence_penalty": 0.0
}
```

### Parameter Explanations

#### 1. model
```json
"model": "gpt-4o"
```

**Options:**
- `gpt-4o` - Latest, most capable
- `gpt-4o-mini` - Fast and economical
- `gpt-4-turbo` - Previous generation

**Choose based on:**
- Task complexity
- Budget constraints
- Speed requirements

---

#### 2. temperature (0.0 - 2.0)

```json
"temperature": 0.7
```

**Controls creativity and randomness:**

| Value | Behavior | Best For |
|-------|----------|----------|
| 0.0 - 0.3 | Focused, deterministic | Math, code, facts |
| 0.4 - 0.7 | Balanced (default) | General conversation |
| 0.8 - 1.2 | Creative, varied | Writing, brainstorming |
| 1.3 - 2.0 | Very creative, unpredictable | Experimental writing |

**Examples:**

**Temperature 0.2 (Factual):**
```
Q: "What is 2+2?"
A: "4"
```

**Temperature 0.7 (Balanced):**
```
Q: "What is 2+2?"
A: "2+2 equals 4. This is a basic arithmetic operation."
```

**Temperature 1.5 (Creative):**
```
Q: "What is 2+2?"
A: "Ah, the classic 2+2! It equals 4, but isn't it fascinating how
this simple equation forms the foundation of mathematics?"
```

---

#### 3. max_tokens

```json
"max_tokens": 1000
```

**Controls response length:**

| Tokens | Approx Words | Use Case |
|--------|--------------|----------|
| 100 | 75 | Quick answers |
| 300 | 225 | Brief explanations |
| 500 | 375 | Short conversations |
| 1000 | 750 | Detailed responses (default) |
| 2000 | 1500 | Long-form content |
| 4000 | 3000 | Extensive analysis |

**Important:**
- Doesn't force AI to use all tokens
- Only sets maximum
- Both input + output count toward context limit
- Higher = more cost if fully used

---

#### 4. top_p (0.0 - 1.0)

```json
"top_p": 1.0
```

**Nucleus sampling - alternative to temperature:**

| Value | Effect |
|-------|--------|
| 0.1 | Very focused, only top 10% probable tokens |
| 0.5 | Moderately focused |
| 1.0 | Consider all tokens (default) |

**Usage:**
- Use `temperature` OR `top_p`, not both
- `top_p`: 0.9 + `temperature`: 0.7 is common combo
- Lower = more predictable, higher = more diverse

---

#### 5. frequency_penalty (0.0 - 2.0)

```json
"frequency_penalty": 0.0
```

**Reduces repetition of tokens:**

| Value | Effect |
|-------|--------|
| 0.0 | No penalty (default) |
| 0.5 | Moderate repetition reduction |
| 1.0 | Strong repetition reduction |
| 2.0 | Maximum penalty |

**Use cases:**
- 0.0: Normal conversation
- 0.3-0.5: Reduce minor repetition
- 0.8-1.5: Creative writing, avoid redundancy
- 2.0: Force maximum diversity (can feel unnatural)

---

#### 6. presence_penalty (0.0 - 2.0)

```json
"presence_penalty": 0.0
```

**Encourages new topics:**

| Value | Effect |
|-------|--------|
| 0.0 | No penalty (default) |
| 0.5 | Encourage new topics |
| 1.0 | Strong topic diversity |
| 2.0 | Maximum penalty |

**Difference from frequency_penalty:**
- **Frequency:** How often a token has been used
- **Presence:** Whether a token has been used at all

**Use cases:**
- 0.0: Normal focused conversation
- 0.3-0.6: Encourage exploration
- 1.0+: Force topic diversity (brainstorming)

---

## Optimization Strategies

### Strategy 1: Budget Optimization

**Goal:** Minimize cost while maintaining quality

```json
{
  "model": "gpt-4o-mini",
  "temperature": 0.5,
  "max_tokens": 500,
  "top_p": 0.9,
  "frequency_penalty": 0.3,
  "presence_penalty": 0.2
}
```

**Expected savings:** 95%+ vs. default GPT-4o

---

### Strategy 2: Speed Optimization

**Goal:** Fastest possible responses

```json
{
  "model": "gpt-4o-mini",
  "temperature": 0.3,
  "max_tokens": 300,
  "top_p": 0.9
}
```

**Expected speed:** 1-2 seconds vs. 3-5 seconds

---

### Strategy 3: Quality Optimization

**Goal:** Best possible responses, cost secondary

```json
{
  "model": "gpt-4o",
  "temperature": 0.7,
  "max_tokens": 2000,
  "top_p": 0.95,
  "frequency_penalty": 0.0,
  "presence_penalty": 0.0
}
```

**Use for:** Complex tasks, important queries

---

### Strategy 4: Creativity Optimization

**Goal:** Maximum creative output

```json
{
  "model": "gpt-4o",
  "temperature": 0.9,
  "max_tokens": 1500,
  "top_p": 1.0,
  "frequency_penalty": 0.5,
  "presence_penalty": 0.6
}
```

**Use for:** Creative writing, brainstorming, ideation

---

## Use Case Configurations

### 1. General Assistant (Default)

```json
{
  "model": "gpt-4o-mini",
  "temperature": 0.7,
  "max_tokens": 1000,
  "system": "You are a helpful AI assistant. Provide clear, accurate, and friendly responses."
}
```

**Cost:** ~$0.003 per conversation

---

### 2. Code Assistant

```json
{
  "model": "gpt-4o",
  "temperature": 0.3,
  "max_tokens": 2000,
  "frequency_penalty": 0.2,
  "system": "You are an expert programmer. Provide clean, well-documented code with explanations. Follow best practices."
}
```

**Why these settings:**
- Low temperature: Consistent, correct code
- High max_tokens: Space for code + explanations
- Slight frequency penalty: Avoid repetitive patterns
- GPT-4o: Better at complex algorithms

**Cost:** ~$0.03 per query

---

### 3. Creative Writer

```json
{
  "model": "gpt-4o",
  "temperature": 0.9,
  "max_tokens": 1500,
  "frequency_penalty": 0.7,
  "presence_penalty": 0.6,
  "system": "You are a creative writer. Write engaging, imaginative content with vivid descriptions and compelling narratives."
}
```

**Why these settings:**
- High temperature: Creative, varied outputs
- Frequency/presence penalties: Avoid repetition
- Higher max_tokens: Long-form content

**Cost:** ~$0.04 per generation

---

### 4. Translator

```json
{
  "model": "gpt-4o-mini",
  "temperature": 0.3,
  "max_tokens": 500,
  "system": "You are a professional translator. Translate accurately while preserving tone, context, and cultural nuances."
}
```

**Why these settings:**
- Low temperature: Accurate translations
- GPT-4o-mini: Cost-effective for translation
- Moderate max_tokens: Most translations fit

**Cost:** ~$0.0002 per translation

---

### 5. Educator/Explainer

```json
{
  "model": "gpt-4o-mini",
  "temperature": 0.6,
  "max_tokens": 800,
  "system": "You are a patient teacher. Explain concepts clearly with examples and analogies. Check for understanding."
}
```

**Why these settings:**
- Moderate temperature: Clear but engaging
- GPT-4o-mini: Sufficient for explanations
- Standard max_tokens: Complete explanations

**Cost:** ~$0.005 per explanation

---

### 6. Data Analyzer

```json
{
  "model": "gpt-4o",
  "temperature": 0.2,
  "max_tokens": 1200,
  "frequency_penalty": 0.3,
  "system": "You are a data analyst. Provide objective analysis with insights, patterns, and recommendations based on data."
}
```

**Why these settings:**
- Very low temperature: Factual, consistent
- GPT-4o: Better at complex analysis
- Frequency penalty: Avoid repetitive phrases

**Cost:** ~$0.025 per analysis

---

### 7. Quick Q&A

```json
{
  "model": "gpt-4o-mini",
  "temperature": 0.2,
  "max_tokens": 150,
  "system": "Provide brief, direct answers. Be concise. One or two sentences maximum."
}
```

**Why these settings:**
- Low temperature: Direct answers
- Very low max_tokens: Force brevity
- GPT-4o-mini: Fast and cheap

**Cost:** ~$0.0001 per question

---

### 8. Brainstorming Partner

```json
{
  "model": "gpt-4o",
  "temperature": 1.0,
  "max_tokens": 1000,
  "frequency_penalty": 0.8,
  "presence_penalty": 0.8,
  "system": "Generate creative ideas and possibilities. Think outside the box. Explore different angles and perspectives."
}
```

**Why these settings:**
- High temperature: Creative ideas
- High penalties: Diverse suggestions
- GPT-4o: More creative capacity

**Cost:** ~$0.02 per session

---

### 9. Professional Writer (Emails, Reports)

```json
{
  "model": "gpt-4o-mini",
  "temperature": 0.5,
  "max_tokens": 800,
  "frequency_penalty": 0.4,
  "system": "Write professional, clear business communications. Use appropriate tone and format."
}
```

**Why these settings:**
- Moderate temperature: Professional yet natural
- Frequency penalty: Avoid corporate jargon repetition
- Sufficient tokens: Complete documents

**Cost:** ~$0.003 per document

---

### 10. Debugging Assistant

```json
{
  "model": "gpt-4o",
  "temperature": 0.4,
  "max_tokens": 1500,
  "system": "Help debug code by analyzing errors, suggesting fixes, and explaining root causes. Provide step-by-step solutions."
}
```

**Why these settings:**
- Low-moderate temperature: Accurate debugging
- High max_tokens: Detailed explanations
- GPT-4o: Better understanding of complex bugs

**Cost:** ~$0.025 per debugging session

---

## Advanced Settings

### System Message Optimization

**Effective system messages:**

✅ **Good:**
```
You are a Python expert. Provide PEP 8 compliant code
with docstrings and type hints. Explain your choices.
```

❌ **Bad:**
```
You are a helpful assistant.
```

**Best practices:**
1. Define clear role
2. Set expectations
3. Specify format
4. Include constraints
5. Keep under 100 tokens

---

### Context Management

**Conversation history structure:**

```json
{
  "messages": [
    {
      "role": "system",
      "content": "System message"
    },
    {
      "role": "user",
      "content": "First question"
    },
    {
      "role": "assistant",
      "content": "First answer"
    },
    {
      "role": "user",
      "content": "Follow-up question"
    }
  ]
}
```

**Optimization strategies:**

1. **Keep last N exchanges:**
   ```
   Store only recent 5 Q&A pairs
   Saves tokens, maintains context
   ```

2. **Summarize old context:**
   ```
   Periodically summarize conversation
   Replace old messages with summary
   ```

3. **Clear for new topics:**
   ```
   Start fresh when topic changes
   Reduces cost and confusion
   ```

---

### Response Formatting

**Use system message to control format:**

**JSON responses:**
```
System: "Always respond in JSON format with keys:
answer, confidence, sources"
```

**Bullet points:**
```
System: "Format all responses as bullet points.
Start each with a dash (-)"
```

**Code only:**
```
System: "Only provide code, no explanations unless asked"
```

---

## Performance Tuning

### Measuring Performance

**Key metrics:**
1. **Response time:** How fast?
2. **Response quality:** How good?
3. **Token usage:** How expensive?
4. **User satisfaction:** How useful?

### Tuning Process

```
1. Start with defaults
2. Test with real queries
3. Measure metrics
4. Adjust one parameter
5. Test again
6. Compare results
7. Iterate
```

### A/B Testing Configurations

**Test format:**
```
Configuration A: temperature 0.5
Configuration B: temperature 0.8

Run 10 test queries on each
Compare quality scores
Choose winner
```

---

## API Best Practices

### 1. Error Handling

```json
Always check for:
- Invalid API key
- Rate limits
- Network errors
- Invalid parameters
- Server errors
```

### 2. Rate Limiting

**Current limits:**
- GPT-4o: 10,000 RPM (requests per minute)
- GPT-4o-mini: 30,000 RPM

**Best practice:**
- Implement exponential backoff
- Respect retry-after headers
- Monitor usage

### 3. Token Management

**Track usage:**
```json
Response includes:
{
  "usage": {
    "prompt_tokens": 50,
    "completion_tokens": 200,
    "total_tokens": 250
  }
}
```

**Use this to:**
- Monitor costs
- Optimize prompts
- Set budgets

### 4. Security

**Protect your API key:**
- ✅ Store securely on device
- ✅ Never commit to version control
- ✅ Rotate regularly
- ✅ Set usage limits
- ❌ Never share publicly
- ❌ Never embed in screenshots

---

## Configuration Templates

### Download Ready-to-Use Configs

**Location:** `/shortcuts/v2.0/configs/`

**Available:**
- `general.json` - Default balanced config
- `code-assistant.json` - Programming help
- `creative-writer.json` - Creative content
- `quick-qa.json` - Fast answers
- `budget.json` - Cost-optimized
- `quality.json` - Best responses

**Usage:**
1. Download config file
2. Import into shortcut
3. Adjust API key
4. Test and modify

---

## Troubleshooting Configurations

### Issue: Responses Too Short

**Solution:**
```json
"max_tokens": 2000  // Increase
"temperature": 0.7  // Ensure not too low
```

### Issue: Responses Too Repetitive

**Solution:**
```json
"frequency_penalty": 0.5  // Increase
"presence_penalty": 0.3   // Add some penalty
```

### Issue: Inconsistent Quality

**Solution:**
```json
"temperature": 0.3  // Decrease for consistency
```

### Issue: Too Expensive

**Solution:**
```json
"model": "gpt-4o-mini"  // Switch model
"max_tokens": 500        // Reduce limit
```

### Issue: Too Slow

**Solution:**
```json
"model": "gpt-4o-mini"  // Faster model
"max_tokens": 300        // Reduce tokens
```

---

## Resources

- 📚 [OpenAI API Documentation](https://platform.openai.com/docs/)
- 🔧 [Parameter Guide](https://platform.openai.com/docs/api-reference/chat)
- 💰 [Pricing](https://openai.com/api/pricing/)
- 📊 [Usage Dashboard](https://platform.openai.com/account/usage)

---

**Experiment and find what works best for your use case!** 🎯

---

[← Back to Main README](../README.md)
