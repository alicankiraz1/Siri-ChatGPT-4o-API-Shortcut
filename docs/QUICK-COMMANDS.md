# ⚡ Quick Commands Guide

Specialized Neptune shortcuts for specific tasks.

## Table of Contents

- [Overview](#overview)
- [Available Quick Commands](#available-quick-commands)
- [How to Install](#how-to-install)
- [Creating Custom Commands](#creating-custom-commands)
- [Command Library](#command-library)
- [Advanced Customization](#advanced-customization)

---

## Overview

Quick Commands are specialized versions of Neptune optimized for specific tasks. They use tailored prompts, models, and settings to deliver the best results for each use case.

### Benefits

- 🎯 **Optimized** - Tuned for specific tasks
- ⚡ **Faster** - Skip general setup
- 💰 **Cost-effective** - Right model for each job
- 🎨 **Customizable** - Easy to modify
- 📱 **Convenient** - Quick Siri access

---

## Available Quick Commands

### 1. 🌍 Universal Translator

**Purpose:** Instant translation between languages

**Features:**
- Translate to/from 50+ languages
- Maintains context and tone
- Handles idioms and expressions

**Usage:**
```
"Hey Siri, Translate"
→ "Translate to Spanish: Hello, how are you?"
→ "¡Hola! ¿Cómo estás?"
```

**Configuration:**
```json
{
  "model": "gpt-4o-mini",
  "temperature": 0.3,
  "max_tokens": 500,
  "system": "You are a professional translator. Translate accurately while preserving tone and context."
}
```

---

### 2. 📝 Text Summarizer

**Purpose:** Condense long texts into key points

**Features:**
- Extract main ideas
- Bullet point format
- Adjustable length (brief/detailed)

**Usage:**
```
"Hey Siri, Summarize"
→ [Paste or speak long text]
→ "Key points: 1) ... 2) ... 3) ..."
```

**Configuration:**
```json
{
  "model": "gpt-4o-mini",
  "temperature": 0.2,
  "max_tokens": 300,
  "system": "Summarize text into 3-5 key bullet points. Be concise and focus on main ideas."
}
```

---

### 3. 💻 Code Helper

**Purpose:** Programming assistance and debugging

**Features:**
- Explain code
- Debug errors
- Generate snippets
- Best practices

**Usage:**
```
"Hey Siri, Code Helper"
→ "Write a Python function to sort a list"
→ [Code with explanation]
```

**Configuration:**
```json
{
  "model": "gpt-4o",
  "temperature": 0.3,
  "max_tokens": 2000,
  "system": "You are an expert programmer. Provide clean, well-commented code with explanations."
}
```

---

### 4. ✍️ Email Writer

**Purpose:** Compose professional emails

**Features:**
- Professional tone
- Various templates (request, apology, thank you, etc.)
- Proofreading

**Usage:**
```
"Hey Siri, Email Writer"
→ "Write a professional email requesting a meeting"
→ [Formatted email with subject and body]
```

**Configuration:**
```json
{
  "model": "gpt-4o-mini",
  "temperature": 0.6,
  "max_tokens": 800,
  "system": "Write professional, courteous emails. Include subject line and well-structured body."
}
```

---

### 5. 🎓 Explain Like I'm Five

**Purpose:** Simplify complex topics

**Features:**
- Simple language
- Clear analogies
- No jargon
- Patient explanations

**Usage:**
```
"Hey Siri, Explain Simple"
→ "Explain quantum computing"
→ [Simple, clear explanation with analogies]
```

**Configuration:**
```json
{
  "model": "gpt-4o-mini",
  "temperature": 0.7,
  "max_tokens": 600,
  "system": "Explain complex topics using simple language, analogies, and examples. Avoid jargon."
}
```

---

### 6. 🎨 Creative Writer

**Purpose:** Creative content generation

**Features:**
- Stories, poems, scripts
- High creativity
- Various styles and tones

**Usage:**
```
"Hey Siri, Creative Writer"
→ "Write a short story about a time traveler"
→ [Creative story]
```

**Configuration:**
```json
{
  "model": "gpt-4o",
  "temperature": 0.9,
  "max_tokens": 1500,
  "system": "You are a creative writer. Write engaging, imaginative content with vivid descriptions."
}
```

---

### 7. 📊 Data Analyzer

**Purpose:** Analyze data and provide insights

**Features:**
- Identify patterns
- Statistical summaries
- Recommendations

**Usage:**
```
"Hey Siri, Analyze Data"
→ "Analyze these sales figures: [data]"
→ [Analysis with insights]
```

**Configuration:**
```json
{
  "model": "gpt-4o",
  "temperature": 0.3,
  "max_tokens": 1000,
  "system": "Analyze data objectively. Provide insights, patterns, and actionable recommendations."
}
```

---

### 8. 🎯 Quick Answer

**Purpose:** Brief, direct answers

**Features:**
- No fluff
- Straight to the point
- Facts only

**Usage:**
```
"Hey Siri, Quick Answer"
→ "What's the capital of France?"
→ "Paris."
```

**Configuration:**
```json
{
  "model": "gpt-4o-mini",
  "temperature": 0.1,
  "max_tokens": 100,
  "system": "Provide brief, direct answers. One or two sentences maximum. Facts only."
}
```

---

### 9. 🔧 Tech Troubleshooter

**Purpose:** Solve technical problems

**Features:**
- Step-by-step solutions
- Common issues database
- Practical fixes

**Usage:**
```
"Hey Siri, Tech Help"
→ "My WiFi keeps disconnecting"
→ [Troubleshooting steps]
```

**Configuration:**
```json
{
  "model": "gpt-4o-mini",
  "temperature": 0.3,
  "max_tokens": 800,
  "system": "Provide clear, step-by-step technical troubleshooting. Start with simple solutions."
}
```

---

### 10. 🌟 Motivation Coach

**Purpose:** Motivational support and advice

**Features:**
- Encouraging tone
- Practical advice
- Positive reinforcement

**Usage:**
```
"Hey Siri, Motivate Me"
→ "I'm feeling overwhelmed with work"
→ [Supportive advice and strategies]
```

**Configuration:**
```json
{
  "model": "gpt-4o-mini",
  "temperature": 0.7,
  "max_tokens": 500,
  "system": "Provide supportive, motivational advice. Be encouraging and practical."
}
```

---

## How to Install

### Method 1: From Repository

```
1. Visit: shortcuts/quick-commands/
2. Choose a command
3. Download .shortcut file
4. Open on your device
5. Add to Shortcuts
6. Configure API key
```

### Method 2: Create From Template

```
1. Duplicate main Neptune shortcut
2. Rename (e.g., "Translate")
3. Edit system message
4. Adjust model settings
5. Test and save
```

### Method 3: Import Configuration

```
1. Copy JSON config from above
2. Edit existing Neptune shortcut
3. Replace API request parameters
4. Save with new name
```

---

## Creating Custom Commands

### Step-by-Step Guide

#### 1. Duplicate Neptune

```
1. Open Shortcuts app
2. Long-press Neptune
3. Select "Duplicate"
4. Rename to your command name
```

#### 2. Customize System Message

The system message defines AI behavior:

```
Examples:

"You are a fitness coach. Provide workout advice and motivation."

"You are a chef. Suggest recipes and cooking tips."

"You are a travel guide. Recommend destinations and travel tips."

"You are a math tutor. Explain concepts clearly with examples."

"You are a business consultant. Provide strategic advice."
```

#### 3. Adjust Parameters

**For factual tasks:**
```json
{
  "temperature": 0.2-0.3,
  "max_tokens": 500-1000
}
```

**For creative tasks:**
```json
{
  "temperature": 0.7-0.9,
  "max_tokens": 1000-2000
}
```

**For quick answers:**
```json
{
  "temperature": 0.1,
  "max_tokens": 100-300
}
```

#### 4. Choose Model

**Use gpt-4o-mini for:**
- Translations
- Summaries
- Quick answers
- Simple tasks

**Use gpt-4o for:**
- Complex code
- Deep analysis
- Creative writing
- Technical tasks

#### 5. Test and Refine

```
1. Test with various inputs
2. Check response quality
3. Adjust temperature if needed
4. Tune max_tokens for length
5. Refine system message
```

---

## Command Library

### Productivity Commands

#### 📋 Meeting Notes
```
System: "Format meeting notes with sections: Attendees, Topics, Action Items, Next Steps."
Model: gpt-4o-mini
Temperature: 0.3
```

#### 📅 Schedule Optimizer
```
System: "Analyze schedule and suggest optimal time allocation and productivity tips."
Model: gpt-4o-mini
Temperature: 0.4
```

#### ✅ Task Prioritizer
```
System: "Analyze tasks and prioritize using Eisenhower Matrix. Provide reasoning."
Model: gpt-4o-mini
Temperature: 0.3
```

### Learning Commands

#### 📖 Study Buddy
```
System: "Help with studying. Create summaries, quiz questions, and memory techniques."
Model: gpt-4o-mini
Temperature: 0.5
```

#### 🔬 Science Explainer
```
System: "Explain scientific concepts clearly with examples and analogies."
Model: gpt-4o
Temperature: 0.6
```

#### 📐 Math Helper
```
System: "Solve math problems step-by-step. Explain each step clearly."
Model: gpt-4o
Temperature: 0.2
```

### Creative Commands

#### 🎭 Story Generator
```
System: "Generate creative stories with engaging plots and characters."
Model: gpt-4o
Temperature: 0.9
```

#### 🎵 Lyrics Writer
```
System: "Write song lyrics with rhythm, rhyme, and emotional depth."
Model: gpt-4o
Temperature: 0.8
```

#### 🎨 Art Prompt Creator
```
System: "Create detailed art prompts for AI image generators like DALL-E, Midjourney."
Model: gpt-4o-mini
Temperature: 0.8
```

### Professional Commands

#### 💼 Business Plan Helper
```
System: "Help create business plans with market analysis and financial projections."
Model: gpt-4o
Temperature: 0.4
```

#### 📊 Report Writer
```
System: "Write professional reports with executive summaries and data analysis."
Model: gpt-4o
Temperature: 0.3
```

#### 🤝 Negotiation Advisor
```
System: "Provide negotiation strategies and talking points."
Model: gpt-4o-mini
Temperature: 0.5
```

### Health & Wellness Commands

#### 🏋️ Workout Planner
```
System: "Create workout plans based on goals, fitness level, and available equipment."
Model: gpt-4o-mini
Temperature: 0.4
```

#### 🥗 Meal Planner
```
System: "Suggest healthy meal plans with recipes and nutritional info."
Model: gpt-4o-mini
Temperature: 0.5
```

#### 🧘 Meditation Guide
```
System: "Provide meditation guidance, breathing exercises, and mindfulness tips."
Model: gpt-4o-mini
Temperature: 0.6
```

---

## Advanced Customization

### Adding Context Variables

Store user preferences:

```
1. Add "Set Variable" action
2. Store: name, preferences, history
3. Include in API request
4. Personalized responses
```

### Multi-Step Commands

Chain actions:

```
1. Get user input
2. Process with AI
3. Format output
4. Save to Notes/Reminders
5. Send notification
```

### Integration Examples

#### With Notes
```
1. Ask question
2. Get AI response
3. Create Note with response
4. Tag and organize
```

#### With Reminders
```
1. Describe task
2. AI breaks into steps
3. Create reminder for each step
4. Set due dates
```

#### With Calendar
```
1. Describe event
2. AI suggests optimal time
3. Create calendar event
4. Send invites
```

### Voice-Only Optimization

For HomePod/Apple Watch:

```
1. Remove visual elements
2. Shorter responses (max_tokens: 300)
3. Conversational tone
4. Clear, spoken format
```

---

## Best Practices

### 1. Naming Conventions

```
✅ Good names:
- "Translate" (clear, concise)
- "Code Helper" (descriptive)
- "Quick Answer" (indicates function)

❌ Bad names:
- "GPT" (too generic)
- "Thing" (unclear)
- "ASDFGHJK" (meaningless)
```

### 2. System Messages

```
✅ Effective:
- Clear role definition
- Specific instructions
- Expected format

❌ Ineffective:
- Vague or generic
- Too long and complex
- Conflicting instructions
```

### 3. Testing

```
Test with:
- Typical use cases
- Edge cases
- Various input lengths
- Different phrasings

Verify:
- Response quality
- Response length
- Cost per use
- Speed
```

### 4. Organization

```
Group by category:
📁 Work
  - Email Writer
  - Report Writer
  - Meeting Notes

📁 Learning
  - Explain Simple
  - Study Buddy
  - Math Helper

📁 Creative
  - Story Generator
  - Lyrics Writer
```

---

## Usage Tips

### Combine Commands

```
1. Use "Translate" to translate text
2. Then "Summarize" to condense
3. Then "Email Writer" to format
```

### Create Workflows

```
Morning Routine:
1. "Quick Answer" - Daily news summary
2. "Schedule Optimizer" - Plan day
3. "Motivation Coach" - Get inspired
```

### Cost Management

```
- Use gpt-4o-mini for most commands
- Reserve gpt-4o for complex tasks
- Monitor usage weekly
- Optimize frequently-used commands
```

---

## Troubleshooting

### Command Not Working

```
Check:
1. API key is set
2. System message is clear
3. Model is correct
4. Parameters are valid
5. Network connection
```

### Poor Responses

```
Adjust:
1. Lower temperature (more focused)
2. Revise system message
3. Increase max_tokens
4. Try different model
5. Rephrase input
```

### Too Slow

```
Optimize:
1. Switch to gpt-4o-mini
2. Reduce max_tokens
3. Remove conversation history
4. Use WiFi
```

---

## Community Commands

**Share your custom commands!**

1. Create your command
2. Test thoroughly
3. Document configuration
4. Submit to repository
5. Help others

**Browse community commands:**
- GitHub Issues with "command" tag
- Pull requests
- Discussions section

---

## Future Quick Commands

**Coming Soon:**

- 🎥 Video Script Writer
- 📸 Photo Caption Generator
- 🗺️ Trip Planner
- 💡 Idea Generator
- 📈 Investment Analyzer
- 🛒 Shopping List Optimizer
- 🎮 Game Master (RPG assistant)
- 🔐 Password Generator

**Vote for what you want!**
- Visit GitHub Discussions
- Upvote feature requests
- Suggest new commands

---

**Ready to create your own Quick Command? Start with the template and customize it to your needs!** 🚀

---

[← Back to Main README](../README.md)
