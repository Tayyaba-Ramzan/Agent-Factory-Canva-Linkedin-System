# Master LinkedIn Content & Design Orchestrator

## Purpose

Orchestrate end-to-end LinkedIn content creation by combining content generation, design optimization, and Canva execution into a single cohesive workflow that produces publication-ready LinkedIn assets.

## When To Use

- Creating complete LinkedIn posts with professional visuals
- Launching new content campaigns
- Building content series with consistent branding
- Rapid content production with quality control
- When you need both written content AND visual design
- Full-service LinkedIn content creation from concept to publish

## Inputs

**Required:**
- `topic`: The subject matter or message (string)
- `content_format`: Desired output format (string)
  - Options: `single_post`, `carousel_series`, `infographic_post`, `stat_highlight`

**Optional:**
- `tone`: Content tone (string: `professional`, `executive`, `founder_story`, `thought_leadership`, `educational`, default: `professional`)
- `brand_voice`: Visual brand personality (string: `corporate`, `startup`, `creative`, `professional`, `bold`, `minimal`, default: `professional`)
- `industry`: Target industry (string, default: `technology`)
- `length`: Content length (string: `short`, `medium`, `long`, default: `medium`)
- `primary_colors`: Brand colors as hex array (array, default: auto-generate)
- `include_canva_creation`: Actually create design in Canva (boolean, default: `true`)

## Outputs

Returns comprehensive content package:

```json
{
  "content_strategy": {
    "objective": "Primary goal of this content",
    "target_audience": "Who this content serves",
    "key_message": "Core takeaway",
    "success_metrics": ["metric1", "metric2"]
  },
  "linkedin_post": {
    "hook": "Opening line",
    "body": "Main content",
    "cta": "Call to action",
    "hashtags": ["tag1", "tag2"],
    "metadata": {}
  },
  "design_recommendations": {
    "brand_system": {},
    "typography": {},
    "color_system": {},
    "layout": {},
    "canva_instructions": {}
  },
  "canva_creation": {
    "design_id": "D1234567890",
    "edit_url": "https://www.canva.com/design/...",
    "view_url": "https://www.canva.com/design/.../view",
    "status": "created",
    "slides": 5
  },
  "publishing_checklist": [
    "Step 1",
    "Step 2"
  ]
}
```

## Instructions

### Workflow Stages

The orchestrator follows a 4-stage workflow:

#### Stage 1: Content Strategy & Generation

**1.1 Define Strategy:**
- Analyze topic for key angles and insights
- Identify target audience and their needs
- Determine primary objective (educate, inspire, convert, engage)
- Establish success metrics

**1.2 Generate LinkedIn Content:**
Apply the LinkedIn Post Content Generator skill:
- Use specified tone or default to `professional`
- Match length to content_format (carousel needs more content)
- Optimize hook for mobile preview
- Structure body for readability
- Create engagement-focused CTA
- Select strategic hashtags

**Content Format Mapping:**
- `single_post`: One complete LinkedIn post, 150-800 words
- `carousel_series`: 5-8 slide content breakdown
- `infographic_post`: Data-driven stat presentation
- `stat_highlight`: Single key statistic with context

#### Stage 2: Design Optimization

**2.1 Analyze Content for Visual Needs:**
- Identify key visual elements from content
- Determine information hierarchy
- Select supporting graphics or icons
- Plan visual storytelling flow

**2.2 Generate Design Specifications:**
Apply the Design Optimization Skill:
- Match brand_voice to visual style
- Create typography system
- Develop color palette (use primary_colors if provided)
- Define layout structure for content_format
- Generate Canva-specific instructions

**Design Type Mapping:**
- `single_post` → Single image (1080x1080)
- `carousel_series` → Multi-slide carousel
- `infographic_post` → Vertical infographic style
- `stat_highlight` → Minimal stat card

#### Stage 3: Canva Creation (If Enabled)

**3.1 Prepare Canva Execution Plan:**

For each content_format, determine:

**Single Post:**
- Canvas size: 1080x1080
- Template approach: Clean, centered layout
- Elements: Headline, supporting text, logo, accent
- Design type: "instagram_post" equivalent

**Carousel Series:**
- Canvas size: 1080x1080 per slide
- Slide count: 5-8 slides
- Slide 1: Cover with title and hook
- Slides 2-N: Content slides with key points
- Final slide: CTA and branding
- Design type: "presentation" or "instagram_post" series

**Infographic Post:**
- Canvas size: 1080x1350 (vertical)
- Structure: Header → Stats/Visuals → Conclusion
- Design type: "instagram_post" (vertical format)

**Stat Highlight:**
- Canvas size: 1080x1080
- Focus: Large number/stat
- Minimal design approach
- Design type: "instagram_post"

**3.2 Execute Canva Creation:**

If `include_canva_creation` is true:

1. **Attempt Canva MCP Generation:**
   - Use `generate-design` tool with appropriate design_type
   - Provide detailed query with all visual specifications
   - Include brand voice, color preferences, layout requirements
   - For carousels: specify slide count and content per slide

2. **Fallback to Template Creation:**
   If generation fails or is unavailable:
   - Use `search-brand-templates` to find suitable template
   - Use `create-design-from-brand-template` if available
   - Or use `import-design-from-url` if template URL provided

3. **Capture Creation Result:**
   - Record design_id
   - Capture edit_url and view_url
   - Note number of slides/pages
   - Document creation method used

4. **Error Handling:**
   - If Canva creation fails, document exact error
   - Explain why creation failed
   - Provide manual creation instructions
   - Do NOT claim design exists if creation failed

#### Stage 4: Publishing Preparation

**4.1 Generate Publishing Checklist:**

Create step-by-step publication guide:

1. **Content Review:**
   - [ ] Proofread post text for errors
   - [ ] Verify tone matches brand voice
   - [ ] Check hashtags are relevant and properly formatted
   - [ ] Confirm CTA is clear and actionable

2. **Design Review:**
   - [ ] Open design in Canva and review all elements
   - [ ] Verify text is readable at thumbnail size
   - [ ] Check color contrast meets accessibility standards
   - [ ] Confirm logo and branding are present
   - [ ] Test mobile view for readability

3. **Export & Upload:**
   - [ ] Export design from Canva (PNG, high quality)
   - [ ] Upload image to LinkedIn post composer
   - [ ] Paste written content into LinkedIn
   - [ ] Add hashtags at end of post
   - [ ] Preview post before publishing

4. **Publishing:**
   - [ ] Schedule or publish immediately
   - [ ] Monitor for first 30 minutes for engagement
   - [ ] Respond to early comments quickly
   - [ ] Share to relevant groups if applicable

5. **Performance Tracking:**
   - [ ] Record baseline metrics (time published)
   - [ ] Check engagement at 1 hour, 24 hours, 7 days
   - [ ] Note what performed well for future content
   - [ ] Iterate based on audience response

**4.2 Optional Enhancements:**

Suggest additional opportunities:
- Repurpose content for other platforms
- Create comment responses in advance
- Schedule follow-up content
- Plan content series continuation

### Quality Assurance

Before returning final output, verify:

**Content Quality:**
- Hook captures attention effectively
- Body provides clear value
- CTA drives desired action
- Hashtags are strategic and relevant
- No spelling or grammar errors

**Design Quality:**
- Visual hierarchy is clear
- Brand consistency maintained
- Accessibility standards met
- Mobile-optimized layout
- Professional execution quality

**Integration Quality:**
- Content and design complement each other
- Message consistency across written and visual
- Unified brand voice throughout
- Publication-ready without further editing

## Constraints

- **Canva Creation:** May fail due to API limits, authentication, or complexity
- **Content Length:** Must fit LinkedIn's 3,000 character limit
- **Design Complexity:** Keep designs executable in Canva without premium features
- **Brand Colors:** Validate provided hex codes are valid
- **Processing Time:** Canva generation may take 30-60 seconds
- **Error Transparency:** Must clearly communicate if Canva creation fails
- **No Simulation:** Never claim design exists without actual Canva MCP success

## Examples

### Example 1: Complete Thought Leadership Post

**Input:**
```json
{
  "topic": "Why AI agents will transform small businesses",
  "content_format": "carousel_series",
  "tone": "thought_leadership",
  "brand_voice": "professional",
  "industry": "technology",
  "include_canva_creation": true
}
```

**Output:**
```json
{
  "content_strategy": {
    "objective": "Position as AI thought leader while educating SMB audience on practical AI adoption",
    "target_audience": "Small business owners, startup founders, entrepreneurs interested in AI",
    "key_message": "AI adoption is now accessible and practical for small businesses, not just enterprises",
    "success_metrics": [
      "Engagement rate >5%",
      "Shares from SMB owners",
      "Comments sharing AI experiences",
      "DM inquiries about implementation"
    ]
  },
  "linkedin_post": {
    "hook": "AI isn't just for tech giants anymore.",
    "body": "AI isn't just for tech giants anymore.\n\nSmall businesses are now the fastest-growing adopters of AI tools. 🚀\n\nI created a carousel breaking down exactly how AI is transforming SMBs:\n\n→ Customer service automation\n→ Content creation at scale\n→ Data-driven decision making\n→ Operational efficiency gains\n→ Competitive advantage strategies\n\nThe barrier to entry? Nearly zero.\n\nThe potential impact? Transformative.\n\nSwipe through to see how businesses like yours are winning with AI. 👉",
    "cta": "Which AI tool has transformed your business? Share in the comments 👇",
    "hashtags": ["#ArtificialIntelligence", "#SmallBusiness", "#AITransformation", "#BusinessGrowth", "#Entrepreneurship"],
    "metadata": {
      "estimated_read_time": "30 seconds",
      "tone_used": "thought_leadership",
      "word_count": 98
    }
  },
  "design_recommendations": {
    "brand_system": {
      "brand_voice": "professional",
      "positioning": "Trusted AI advisor for small business transformation",
      "consistency_guidelines": [
        "Clean, modern layouts with technology-forward aesthetic",
        "Consistent blue accent throughout all slides",
        "Professional sans-serif typography",
        "Logo on every slide (bottom right)"
      ]
    },
    "typography": {
      "heading_primary": "Montserrat Bold, 68pt, #1A1A2E",
      "heading_secondary": "Montserrat SemiBold, 36pt, #4A5568",
      "body_text": "Inter Regular, 22pt, #2D3748",
      "accent_text": "Inter SemiBold, 16pt, #4A90E2"
    },
    "color_system": {
      "primary_palette": ["#1A1A2E", "#FFFFFF"],
      "secondary_palette": ["#F8F9FA", "#E2E8F0"],
      "accent_palette": ["#4A90E2", "#00C853"],
      "wcag_compliance": "All combinations meet WCAG AA standards"
    },
    "layout": {
      "canvas_size": "1080x1080 per slide, 6 slides total",
      "structure": "Cover → 4 content slides → CTA slide",
      "margins": "60px all sides",
      "visual_hierarchy": "Headline 40%, content 50%, branding 10%"
    },
    "canva_instructions": {
      "slide_breakdown": [
        "Slide 1: 'AI Agents Transform Small Business' large headline, tech icon, swipe indicator",
        "Slide 2: 'Customer Service' - chatbot icon, 70% automation stat, benefits list",
        "Slide 3: 'Content Creation' - content icon, 3x productivity stat, use cases",
        "Slide 4: 'Data Analysis' - graph icon, insights in minutes claim, examples",
        "Slide 5: 'Operations' - automation icon, efficiency gains, real results",
        "Slide 6: 'Ready to Transform?' CTA, follow prompt, social handles"
      ]
    }
  },
  "canva_creation": {
    "design_id": "DABCdef1234",
    "edit_url": "https://www.canva.com/design/DABCdef1234/edit",
    "view_url": "https://www.canva.com/design/DABCdef1234/view",
    "status": "created",
    "slides": 6,
    "creation_method": "generate-design",
    "notes": "Successfully generated professional carousel with all 6 slides"
  },
  "publishing_checklist": [
    "✓ Content reviewed and approved",
    "→ Open Canva design and review all 6 slides",
    "→ Export as PNG (all pages, high quality)",
    "→ Upload carousel to LinkedIn (all 6 images in order)",
    "→ Paste post content into LinkedIn composer",
    "→ Add hashtags at the end",
    "→ Preview post to ensure carousel displays correctly",
    "→ Publish and monitor engagement",
    "→ Respond to comments within first hour"
  ]
}
```

### Example 2: Simple Stat Post

**Input:**
```json
{
  "topic": "70% of businesses using AI report increased productivity",
  "content_format": "stat_highlight",
  "tone": "professional",
  "brand_voice": "minimal",
  "include_canva_creation": true
}
```

**Output:**
```json
{
  "content_strategy": {
    "objective": "Drive awareness of AI productivity benefits with compelling statistic",
    "target_audience": "Business decision-makers considering AI adoption",
    "key_message": "AI delivers measurable productivity gains",
    "success_metrics": ["High engagement rate on visual", "Saves and shares", "Comments asking for details"]
  },
  "linkedin_post": {
    "hook": "70% of businesses report this after adopting AI:",
    "body": "70% of businesses report this after adopting AI:\n\nIncreased productivity.\n\nNot marginal gains. Transformative improvement.\n\n• Customer service: 3x faster response times\n• Content creation: 5 hours saved per week\n• Data analysis: Real-time insights vs. days of work\n• Operations: 40% reduction in manual tasks\n\nThe productivity revolution isn't coming.\n\nIt's already here.",
    "cta": "How has AI impacted your team's productivity?",
    "hashtags": ["#Productivity", "#AI", "#BusinessEfficiency", "#WorkSmart"],
    "metadata": {
      "estimated_read_time": "25 seconds",
      "tone_used": "professional",
      "word_count": 74
    }
  },
  "design_recommendations": {
    "brand_system": {
      "brand_voice": "minimal",
      "positioning": "Data-driven business intelligence",
      "consistency_guidelines": ["Maximum white space", "Single focal point", "Monochrome with accent"]
    },
    "typography": {
      "heading_primary": "Inter Light, 120pt, #1A1A2E",
      "heading_secondary": "Inter Regular, 28pt, #4A5568",
      "body_text": "Inter Light, 18pt, #718096"
    },
    "color_system": {
      "primary_palette": ["#FFFFFF", "#1A1A2E"],
      "secondary_palette": ["#F7FAFC"],
      "accent_palette": ["#4A90E2"]
    },
    "layout": {
      "canvas_size": "1080x1080",
      "structure": "Centered stat with minimal supporting text",
      "margins": "120px all sides"
    }
  },
  "canva_creation": {
    "design_id": "DXYZ9876543",
    "edit_url": "https://www.canva.com/design/DXYZ9876543/edit",
    "view_url": "https://www.canva.com/design/DXYZ9876543/view",
    "status": "created",
    "slides": 1,
    "creation_method": "generate-design"
  },
  "publishing_checklist": [
    "✓ Content reviewed",
    "→ Review Canva design",
    "→ Export PNG",
    "→ Upload to LinkedIn with post text",
    "→ Publish"
  ]
}
```

## Success Criteria

A successful orchestration delivers:

- **Complete Content Package:** Written post + design specifications + Canva asset
- **Brand Consistency:** Unified voice across content and visual
- **Publication Ready:** No additional editing or design work needed
- **Quality Assurance:** All elements reviewed for professionalism
- **Clear Instructions:** Step-by-step publishing guidance
- **Actual Deliverables:** Real Canva design (not just specifications)
- **Error Transparency:** Clear communication if any step fails

### Validation Checklist

- [ ] Content strategy is clearly defined
- [ ] LinkedIn post meets quality standards
- [ ] Design recommendations are comprehensive
- [ ] Canva creation attempted (if enabled)
- [ ] Design URL is valid and accessible (if created)
- [ ] Publishing checklist is actionable
- [ ] All outputs are cohesive and aligned
- [ ] Professional quality throughout
- [ ] No fabricated data or links
- [ ] Error messages are clear (if applicable)

---

**Version:** 1.0  
**Last Updated:** 2026-06-21  
**Skill Type:** Orchestrator  
**Dependencies:** LinkedIn Post Skill, Design Optimization Skill, Canva MCP
