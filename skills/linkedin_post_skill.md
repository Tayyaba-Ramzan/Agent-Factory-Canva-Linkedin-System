# LinkedIn Post Content Generator

## Purpose

Generate high-converting LinkedIn posts optimized for engagement, reach, and professional credibility across multiple content formats and tones.

## When To Use

- Creating thought leadership content
- Sharing company announcements
- Educational content creation
- Founder storytelling
- Professional networking posts
- Industry insights and trends
- Case studies and success stories

## Inputs

**Required:**
- `topic`: The main subject or message (string)
- `tone`: Content tone style (string)
  - Options: `professional`, `executive`, `founder_story`, `thought_leadership`, `educational`

**Optional:**
- `industry`: Target industry context (string, default: "general business")
- `audience`: Target audience type (string, default: "professionals")
- `length`: Post length preference (string: `short` 150-300 chars, `medium` 300-800 chars, `long` 800-1500 chars, default: `medium`)
- `cta_type`: Call-to-action style (string: `engagement`, `link`, `dm`, `none`, default: `engagement`)
- `include_stats`: Include statistics or data points (boolean, default: false)

## Outputs

Returns structured LinkedIn post containing:

```json
{
  "hook": "Attention-grabbing opening line",
  "body": "Main post content with proper formatting",
  "cta": "Clear call-to-action",
  "hashtags": ["hashtag1", "hashtag2", "hashtag3"],
  "metadata": {
    "estimated_read_time": "30 seconds",
    "tone_used": "professional",
    "word_count": 150
  }
}
```

## Instructions

### 1. Hook Creation

Generate a compelling hook using these frameworks:

**Pattern Interrupt:**
- Bold statement: "Most [industry] professionals get this wrong:"
- Controversial opinion: "Unpopular opinion: [statement]"
- Statistical surprise: "[X]% of [audience] don't know this:"

**Curiosity Gap:**
- "Here's what nobody tells you about [topic]:"
- "I learned this lesson the hard way:"
- "After [X years/projects], I finally understand:"

**Direct Value:**
- "[Number] ways to [achieve outcome]"
- "How we [achieved result] in [timeframe]"
- "The simple framework that [delivers benefit]"

**Story Opening:**
- "3 years ago, I [situation]..."
- "Last week, something unexpected happened:"
- "I'll never forget the moment when..."

### 2. Body Content Structure

**Professional Tone:**
- Clear, concise statements
- Industry-relevant insights
- Evidence-based claims
- Professional language
- Actionable takeaways

**Executive Tone:**
- Strategic perspective
- High-level insights
- Leadership principles
- Decision-making frameworks
- Business impact focus

**Founder Story Tone:**
- Personal narrative
- Vulnerable moments
- Lessons learned
- Behind-the-scenes insights
- Authentic voice

**Thought Leadership Tone:**
- Industry trends analysis
- Future predictions
- Innovative perspectives
- Challenge conventional wisdom
- Educational depth

**Educational Tone:**
- Step-by-step guidance
- Clear explanations
- Practical examples
- Actionable advice
- Skill-building focus

### 3. Formatting Rules

- Use single line breaks for readability
- Add double line breaks between sections
- Use emojis sparingly (max 3-5 per post)
- Bold key phrases with **text**
- Use bullet points with • or numbered lists
- Maximum 3,000 characters total
- Break up text walls (no more than 4 lines per paragraph)

### 4. CTA Framework

**Engagement CTAs:**
- "What's your experience with [topic]?"
- "Drop a 💡 if this resonates"
- "What would you add to this list?"
- "Share your thoughts in the comments"

**Link CTAs:**
- "Full guide in the comments 👇"
- "Link to [resource] in my featured section"
- "Read the complete breakdown here:"

**DM CTAs:**
- "DM me '[keyword]' for the template"
- "Send me a message if you want to discuss this"
- "Reach out if you're facing this challenge"

**None:**
- Value-only post, no explicit CTA

### 5. Hashtag Strategy

Generate 3-5 relevant hashtags:

**Tier 1 - Broad Reach (500K+ posts):**
- #Leadership, #Business, #Technology, #Marketing

**Tier 2 - Targeted (50K-500K posts):**
- #StartupLife, #ProductManagement, #SaaS, #RemoteWork

**Tier 3 - Niche (5K-50K posts):**
- Industry-specific or topic-specific tags

**Mix formula:** 1 Tier 1 + 2-3 Tier 2 + 1-2 Tier 3

## Constraints

- Total character limit: 3,000 (LinkedIn max)
- Optimal engagement length: 150-300 characters (shows without "see more")
- Hook must be under 100 characters for mobile preview
- Maximum 30 hashtags (recommend 3-5 for quality)
- Avoid promotional language in body
- No external links in body (use comments or featured section)
- Maintain professional standards (no profanity, no controversial politics)

## Examples

### Example 1: Thought Leadership

**Input:**
```json
{
  "topic": "AI adoption in small business",
  "tone": "thought_leadership",
  "length": "medium",
  "cta_type": "engagement"
}
```

**Output:**
```json
{
  "hook": "AI isn't just for tech giants anymore.",
  "body": "AI isn't just for tech giants anymore.\n\nSmall businesses are now the fastest-growing adopters of AI tools.\n\nHere's what's changing:\n\n• Customer service: AI chatbots handling 70% of inquiries\n• Content creation: Marketing teams 3x more productive\n• Data analysis: Insights that once took days now take minutes\n• Operations: Automating repetitive tasks = more human time for strategy\n\nThe barrier to entry? Nearly zero.\n\nTools like ChatGPT, Canva AI, and automation platforms cost less than hiring one employee.\n\nBut here's the real insight:\n\nIt's not about replacing people. It's about augmenting them.\n\nThe businesses winning right now are combining AI efficiency with human creativity.\n\nThat's the competitive advantage.",
  "cta": "How is your business using AI? Share in the comments 👇",
  "hashtags": ["#ArtificialIntelligence", "#SmallBusiness", "#BusinessGrowth", "#AITools", "#Entrepreneurship"],
  "metadata": {
    "estimated_read_time": "45 seconds",
    "tone_used": "thought_leadership",
    "word_count": 142
  }
}
```

### Example 2: Founder Story

**Input:**
```json
{
  "topic": "First major product failure",
  "tone": "founder_story",
  "length": "long",
  "cta_type": "engagement"
}
```

**Output:**
```json
{
  "hook": "We lost $50K in 6 weeks. Here's what I learned:",
  "body": "We lost $50K in 6 weeks. Here's what I learned:\n\nTwo years ago, we launched a feature our team was convinced would be a game-changer.\n\nWe spent months building it. The design was beautiful. The code was solid.\n\nBut we forgot one critical thing:\n\nWe never asked our customers if they actually wanted it.\n\nWeek 1: Launch day. Crickets.\nWeek 2: Support tickets about bugs, zero usage.\nWeek 3: One customer used it. Once.\nWeek 6: We pulled the feature entirely.\n\nThe hard truth:\n\n→ We built what we wanted to build, not what users needed\n→ We skipped validation because we were \"certain\"\n→ We confused excitement with evidence\n\nThat $50K lesson changed everything:\n\nNow, before writing a single line of code:\n• We interview 20+ customers\n• We validate the problem, not just the solution\n• We build MVPs in days, not months\n• We let data, not opinions, guide decisions\n\nFailure isn't the opposite of success.\n\nIt's the tuition you pay for wisdom.",
  "cta": "What's the biggest lesson a failure taught you?",
  "hashtags": ["#FounderJourney", "#StartupLessons", "#Entrepreneurship", "#ProductDevelopment"],
  "metadata": {
    "estimated_read_time": "1 minute",
    "tone_used": "founder_story",
    "word_count": 186
  }
}
```

### Example 3: Educational

**Input:**
```json
{
  "topic": "Writing better cold emails",
  "tone": "educational",
  "length": "medium",
  "cta_type": "engagement"
}
```

**Output:**
```json
{
  "hook": "Your cold emails are being ignored. Here's the fix:",
  "body": "Your cold emails are being ignored. Here's the fix:\n\nMost cold emails fail because they're all about YOU.\n\nHere's the framework that gets 40%+ response rates:\n\n1. **Personalized Hook** (15 seconds of research)\n   \"I noticed you recently [specific action]...\"\n\n2. **Relevant Problem** (their pain, not your product)\n   \"Most [their role] struggle with [specific challenge]\"\n\n3. **Credible Proof** (one line, one result)\n   \"We helped [similar company] achieve [specific outcome]\"\n\n4. **Easy Next Step** (low friction ask)\n   \"Worth a 15-minute conversation?\"\n\nWhat NOT to do:\n❌ Generic templates\n❌ Talking about your company for 3 paragraphs\n❌ Asking for 30-60 minute calls\n❌ Multiple asks in one email\n\nThe subject line?\n\nSimple: \"Quick question about [their company]\" or \"[Mutual connection] suggested I reach out\"\n\nRemember: They don't care about your product.\n\nThey care about solving their problem.",
  "cta": "What's your best cold email tip? Drop it below 👇",
  "hashtags": ["#SalesTips", "#EmailMarketing", #B2BSales", "#BusinessDevelopment"],
  "metadata": {
    "estimated_read_time": "50 seconds",
    "tone_used": "educational",
    "word_count": 156
  }
}
```

## Success Criteria

A successful LinkedIn post should achieve:

- **Hook Impact:** First line captures attention and encourages reading
- **Value Delivery:** Provides clear, actionable insights or perspective
- **Readability:** Easy to scan on mobile, well-formatted with breaks
- **Tone Consistency:** Matches requested tone throughout
- **Engagement Potential:** Naturally encourages comments and shares
- **Professional Quality:** Free of errors, maintains credibility
- **CTA Clarity:** Clear next action for the reader
- **Hashtag Relevance:** Tags match content and target audience

### Quality Checklist

Before delivering output, verify:

- [ ] Hook is under 100 characters
- [ ] Post is properly formatted with line breaks
- [ ] No text walls (max 4 lines per paragraph)
- [ ] Tone matches input specification
- [ ] CTA matches input type
- [ ] 3-5 relevant hashtags included
- [ ] Content provides clear value
- [ ] Professional standards maintained
- [ ] Mobile-friendly formatting
- [ ] Character count within limits

---

**Version:** 1.0  
**Last Updated:** 2026-06-21  
**Skill Type:** Content Generation  
**Dependencies:** None
