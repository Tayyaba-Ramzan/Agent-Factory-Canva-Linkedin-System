# Design Optimization Skill

## Purpose

Generate comprehensive visual design recommendations for LinkedIn content that ensures brand consistency, accessibility compliance, and maximum engagement through professional design principles optimized for Canva execution.

## When To Use

- Creating LinkedIn visual content strategy
- Optimizing existing designs for better performance
- Building brand-consistent social media assets
- Ensuring accessibility compliance (WCAG AA)
- Preparing design specifications for Canva creation
- Developing visual content systems
- Auditing design quality before publication

## Inputs

**Required:**
- `content_type`: Type of LinkedIn visual (string)
  - Options: `single_image`, `carousel`, `infographic`, `presentation`, `quote_card`, `stat_card`
- `message`: Core message or content theme (string)
- `brand_voice`: Brand personality (string)
  - Options: `corporate`, `startup`, `creative`, `professional`, `bold`, `minimal`

**Optional:**
- `primary_colors`: Existing brand colors as hex codes (array of strings, default: auto-generate)
- `industry`: Target industry for style guidance (string, default: "technology")
- `complexity`: Design complexity level (string: `simple`, `moderate`, `complex`, default: `moderate`)
- `mobile_first`: Prioritize mobile readability (boolean, default: true)
- `include_photos`: Use photography vs graphics (boolean, default: false)

## Outputs

Returns comprehensive design specification:

```json
{
  "brand_system": {
    "brand_voice": "professional",
    "positioning": "Expert authority in [industry]",
    "consistency_guidelines": ["rule1", "rule2"]
  },
  "typography": {
    "heading_primary": "Font family, size, weight, line-height",
    "heading_secondary": "Font family, size, weight, line-height",
    "body_text": "Font family, size, weight, line-height",
    "accent_text": "Font family, size, weight, line-height",
    "accessibility_notes": ["guideline1", "guideline2"]
  },
  "color_system": {
    "primary_palette": ["#hex1", "#hex2"],
    "secondary_palette": ["#hex1", "#hex2"],
    "accent_palette": ["#hex1", "#hex2"],
    "wcag_compliance": "AA compliant details"
  },
  "layout": {
    "canvas_size": "1080x1080 or 1200x628",
    "grid_system": "Layout grid specification",
    "margins": "Margin specifications",
    "visual_hierarchy": "Hierarchy description",
    "alignment_rules": ["rule1", "rule2"]
  },
  "canva_instructions": {
    "template_type": "Canva template recommendation",
    "element_structure": ["element1", "element2"],
    "export_settings": "PNG 1080x1080, RGB",
    "optimization_tips": ["tip1", "tip2"]
  }
}
```

## Instructions

### 1. Brand System Analysis

**Brand Voice Mapping:**

- **Corporate:** Professional, trustworthy, established authority
  - Colors: Navy, gray, white with accent blue
  - Typography: Traditional serif or clean sans-serif
  - Style: Structured, balanced, formal

- **Startup:** Innovative, energetic, disruptive
  - Colors: Bright blues, purples, vibrant accents
  - Typography: Modern sans-serif, geometric
  - Style: Dynamic, asymmetric, bold

- **Creative:** Artistic, unique, expressive
  - Colors: Diverse palette, bold combinations
  - Typography: Display fonts, creative hierarchy
  - Style: Experimental, artistic, visual-heavy

- **Professional:** Credible, competent, reliable
  - Colors: Blue, green, neutral tones
  - Typography: Clean sans-serif, readable
  - Style: Clean, organized, approachable

- **Bold:** Confident, distinctive, attention-grabbing
  - Colors: High contrast, saturated colors
  - Typography: Heavy weights, large scale
  - Style: High contrast, dramatic, impactful

- **Minimal:** Refined, focused, sophisticated
  - Colors: Monochrome with single accent
  - Typography: Light weights, ample white space
  - Style: Simple, elegant, spacious

**Positioning Statement Template:**
"[Brand] is the [category position] that helps [target audience] achieve [primary benefit] through [unique approach]."

**Consistency Guidelines:**
- Visual signature: Consistent element that appears in every design
- Color usage: Primary/secondary/accent allocation (60/30/10 rule)
- Typography hierarchy: Never use more than 3 font styles per design
- Logo placement: Consistent position (usually bottom right or corner)
- Spacing system: Use consistent padding multiples (8px, 16px, 24px, 32px)

### 2. Typography System

**Heading Primary (Main Title):**
- **Purpose:** Capture attention, communicate main message
- **LinkedIn Specs:**
  - Single image: 48-72pt, bold/black weight
  - Carousel: 60-80pt, bold/black weight
  - Size guides: Must be readable at thumbnail size (200px wide)
- **Recommended Fonts:** Montserrat, Poppins, Inter, Helvetica Neue, Arial (safe)
- **Line Height:** 1.1-1.2 for headlines
- **Max Characters:** 40-50 for optimal impact

**Heading Secondary (Subheading):**
- **Purpose:** Support main message, provide context
- **LinkedIn Specs:**
  - Single image: 28-36pt, medium/semibold weight
  - Carousel: 32-40pt, medium/semibold weight
- **Contrast:** 50-60% smaller than primary heading
- **Line Height:** 1.2-1.3

**Body Text:**
- **Purpose:** Supporting details, explanations
- **LinkedIn Specs:**
  - Single image: 18-24pt, regular weight
  - Carousel: 20-28pt, regular weight
- **Line Height:** 1.4-1.6 for readability
- **Max Line Length:** 50-70 characters

**Accent Text (Labels, CTAs, Notes):**
- **Purpose:** Metadata, calls-to-action, emphasis
- **LinkedIn Specs:** 14-18pt, medium/bold weight
- **Style:** Often all caps, tracked (letter-spacing +5-10%)

**Accessibility Requirements:**
- Minimum contrast ratio: 4.5:1 for body text (WCAG AA)
- Minimum contrast ratio: 3:1 for large text (18pt+)
- Avoid light text weights on colored backgrounds
- Never use text smaller than 16pt for essential information
- Test readability at mobile thumbnail size (120px wide)

### 3. Color System Design

**Primary Palette (Brand Foundation):**
- **Purpose:** Main brand colors, backgrounds, key elements
- **Quantity:** 2-3 colors maximum
- **Usage:** 60% of design space
- **LinkedIn Optimized:**
  - Dark backgrounds: #1A1A2E, #16213E, #0F3460
  - Light backgrounds: #F8F9FA, #FFFFFF, #F0F0F0
  - Professional blues: #0077B5 (LinkedIn blue), #1877F2, #4A90E2

**Secondary Palette (Supporting Colors):**
- **Purpose:** Contrast, section separation, variety
- **Quantity:** 2-3 colors
- **Usage:** 30% of design space
- **Examples:**
  - Warm neutrals: #F5F5F5, #E8E8E8, #D1D1D1
  - Cool tones: #E3F2FD, #F3E5F5, #E8EAF6

**Accent Palette (Highlight & CTA):**
- **Purpose:** Draw attention, CTAs, key data points
- **Quantity:** 1-2 colors
- **Usage:** 10% of design space
- **High-impact options:**
  - Energetic: #FF6B6B, #FF6F61, #F94144
  - Professional: #4CAF50, #00BFA5, #00C853
  - Premium: #9C27B0, #7B1FA2, #6A1B9A

**WCAG AA Compliance Check:**

Generate compliant combinations:
- **Dark text on light:** #1A1A1A on #FFFFFF = 19.6:1 ✓
- **Light text on dark:** #FFFFFF on #1A1A2E = 16.8:1 ✓
- **Colored text:** #0077B5 on #FFFFFF = 4.6:1 ✓
- **Avoid:** Light gray text on white (#CCCCCC on #FFFFFF = 2.8:1 ✗)

**Color Psychology for LinkedIn:**
- **Blue:** Trust, professionalism, corporate (most used)
- **Green:** Growth, success, finance, sustainability
- **Purple:** Innovation, creativity, premium
- **Orange:** Energy, enthusiasm, call-to-action
- **Red:** Urgency, importance, bold statements (use sparingly)
- **Black/Gray:** Sophistication, authority, minimal

### 4. Layout Systems

**Single Image Post (1200x628 or 1080x1080):**

```
Structure:
┌─────────────────────────────┐
│  [Margin 40-60px]           │
│  ┌─────────────────────┐    │
│  │ MAIN HEADLINE       │    │
│  │ (Top/Center)        │    │
│  ├─────────────────────┤    │
│  │ Supporting visual   │    │
│  │ or icon             │    │
│  ├─────────────────────┤    │
│  │ Body text/CTA       │    │
│  └─────────────────────┘    │
│  [Logo bottom right]        │
└─────────────────────────────┘
```

**Key Rules:**
- Safe zone: 40-60px margin on all sides
- Visual hierarchy: 40% headline, 40% visual, 20% details
- Balance: Center-aligned or rule-of-thirds composition
- Breathing room: Don't fill every pixel

**Carousel (1080x1080, 3-10 slides):**

```
Slide 1 (Cover):
┌─────────────────────────────┐
│         TITLE               │
│      Eye-catching           │
│        visual               │
│                             │
│    Value proposition        │
└─────────────────────────────┘

Slides 2-N (Content):
┌─────────────────────────────┐
│  • Point one                │
│  • Point two                │
│  • Point three              │
│                             │
│  [Supporting visual]        │
└─────────────────────────────┘

Final Slide (CTA):
┌─────────────────────────────┐
│     CLEAR CALL              │
│      TO ACTION              │
│                             │
│   [Social handles]          │
│   [Logo]                    │
└─────────────────────────────┘
```

**Carousel Best Practices:**
- Consistent template across all slides
- Number indicators (1/5, 2/5, etc.)
- Swipe indicator on slide 1
- Progressive disclosure: one concept per slide
- Visual consistency: same color scheme throughout

**Infographic (800x2000 vertical):**

```
Structure:
┌─────────────────┐
│  HEADLINE       │ 15%
├─────────────────┤
│  Stat/Visual 1  │ 20%
├─────────────────┤
│  Stat/Visual 2  │ 20%
├─────────────────┤
│  Stat/Visual 3  │ 20%
├─────────────────┤
│  Conclusion     │ 15%
├─────────────────┤
│  CTA + Logo     │ 10%
└─────────────────┘
```

**Infographic Principles:**
- Data visualization: Use charts, icons, graphics
- Flow: Top-to-bottom reading pattern
- Chunk information: Separate sections with lines or color blocks
- Icon consistency: Same style throughout

**Presentation Slide (1920x1080 or 16:9):**

```
┌─────────────────────────────────────┐
│  SLIDE TITLE                        │
│                                     │
│  • Key point                        │
│  • Key point                        │
│  • Key point                        │
│                                     │
│           [Visual support]          │
│                                     │
│  Slide 12 | Brand Name              │
└─────────────────────────────────────┘
```

**Grid System:**
- 12-column grid for flexible layouts
- 8px baseline grid for vertical rhythm
- Golden ratio (1:1.618) for visual balance
- Rule of thirds for focal points

**Margins & Padding:**
- Outer margins: 40-80px (4-8% of canvas)
- Element spacing: 16px, 24px, 32px (multiples of 8)
- Text padding: Minimum 16px from edges
- Safe zone: Keep critical content 10% from edges

**Visual Hierarchy Principles:**
- **Size:** Larger = more important
- **Color:** High contrast = primary focus
- **Position:** Top-left = first viewed
- **White space:** Isolation = emphasis
- **Typography:** Bold/heavy = attention

**Alignment Rules:**
- Stick to one alignment per design (left, center, or right)
- Align elements to a grid
- Create visual connections through alignment
- Use consistent margins throughout

### 5. Canva Optimization

**Template Selection by Content Type:**

- **Single Image:**
  - Start with: "LinkedIn Post" or "Instagram Post" template
  - Dimensions: 1080x1080 or 1200x628
  - Complexity: Low (3-5 elements max)

- **Carousel:**
  - Start with: "Instagram Carousel" template
  - Dimensions: 1080x1080 per slide
  - Slides: 3-8 optimal (max 10)
  - Consistency: Use same background across slides

- **Infographic:**
  - Start with: "Infographic" template
  - Dimensions: 800x2000 vertical
  - Sections: 4-6 distinct areas

- **Presentation:**
  - Start with: "Presentation" template
  - Dimensions: 1920x1080 (16:9)
  - Slides: 5-15 for LinkedIn sharing

**Element Structure:**

1. **Background Layer:**
   - Solid color, gradient, or subtle pattern
   - Avoid busy textures that compete with text

2. **Content Layer:**
   - Text blocks with proper hierarchy
   - Icons or illustrations
   - Data visualizations
   - Photos (with overlays if text is on top)

3. **Accent Layer:**
   - Decorative elements (lines, shapes)
   - Brand elements (logo, pattern)
   - CTA buttons or labels

4. **Foreground Layer:**
   - Logo (10-15% of canvas size)
   - Social handles
   - Page numbers (for multi-slide)

**Canva-Specific Tips:**

- **Use Canva Fonts:**
  - Montserrat, Poppins, Lexend, Anton, Bebas Neue, League Spartan
  - Avoid rarely-used fonts that may not render properly

- **Smart Elements:**
  - Use Canva's grids for photo layouts
  - Leverage shape masks for professional photo treatments
  - Use frame elements for consistent image sizing

- **Spacing:**
  - Use Canva's snap-to guides
  - Enable ruler for precise measurements
  - Duplicate elements to maintain consistency

- **Brand Kit:**
  - Upload brand colors to palette
  - Save logo as transparent PNG
  - Create templates for reuse

**Export Settings:**

- **Format:** PNG (for sharp graphics) or JPG (for photo-heavy)
- **Quality:** High quality / 300 DPI for best results
- **Size:** Standard (1080x1080) or custom dimensions
- **Transparency:** PNG with transparent background if needed
- **File size:** Optimize to <5MB for faster LinkedIn upload

**Mobile Readability:**

- **Thumb-stopping test:** Is the message clear at 300px wide?
- **Text size:** Nothing smaller than 16pt for essential info
- **Contrast:** Test with grayscale filter
- **Simplicity:** Remove non-essential elements
- **Focus:** One clear focal point

**Pre-Export Checklist:**
- [ ] All text is readable at thumbnail size
- [ ] Color contrast meets WCAG AA (4.5:1 minimum)
- [ ] Visual hierarchy is clear (can understand in 3 seconds)
- [ ] Brand elements present (logo, colors, fonts)
- [ ] No spelling or grammatical errors
- [ ] Alignment is consistent throughout
- [ ] White space is balanced
- [ ] Export dimensions are correct
- [ ] File size is optimized

## Constraints

- **File Size:** Maximum 5MB per image for LinkedIn
- **Dimensions:** 
  - Single image: 1200x628 or 1080x1080
  - Carousel: 1080x1080 per slide
  - Infographic: 800x2000 vertical
- **Text Readability:** Minimum 16pt font size
- **Contrast Ratio:** Minimum 4.5:1 for body text (WCAG AA)
- **Color Complexity:** Maximum 5 colors per design
- **Font Variety:** Maximum 2-3 font families per design
- **Visual Clutter:** Follow 60-30-10 rule (primary-secondary-accent)
- **Brand Consistency:** Maintain visual signature across all designs

## Examples

### Example 1: Professional Single Image

**Input:**
```json
{
  "content_type": "single_image",
  "message": "AI agents transforming small business",
  "brand_voice": "professional",
  "industry": "technology"
}
```

**Output:**
```json
{
  "brand_system": {
    "brand_voice": "professional",
    "positioning": "Trusted technology advisor helping businesses leverage AI innovation",
    "consistency_guidelines": [
      "Always include subtle grid pattern in background",
      "Logo placement: bottom right with 40px margin",
      "Use primary blue for all headlines"
    ]
  },
  "typography": {
    "heading_primary": "Montserrat Bold, 64pt, line-height 1.2, color #1A1A2E",
    "heading_secondary": "Montserrat Medium, 32pt, line-height 1.3, color #4A5568",
    "body_text": "Inter Regular, 20pt, line-height 1.5, color #2D3748",
    "accent_text": "Inter SemiBold, 16pt, uppercase, letter-spacing 5%, color #4A90E2",
    "accessibility_notes": [
      "Primary text on white: 19.2:1 contrast ratio (AAA)",
      "Secondary text on white: 8.1:1 contrast ratio (AAA)",
      "Minimum font size 16pt ensures readability on mobile"
    ]
  },
  "color_system": {
    "primary_palette": ["#1A1A2E", "#FFFFFF"],
    "secondary_palette": ["#F8F9FA", "#E2E8F0"],
    "accent_palette": ["#4A90E2", "#00C853"],
    "wcag_compliance": "All color combinations meet WCAG AA standards. Primary text (#1A1A2E) on white background: 19.2:1 ratio. Accent blue (#4A90E2) on white: 4.9:1 ratio. Green accent (#00C853) on white: 4.2:1 ratio."
  },
  "layout": {
    "canvas_size": "1080x1080",
    "grid_system": "12-column grid with 16px gutters",
    "margins": "60px all sides for safe zone",
    "visual_hierarchy": "Top third: Main headline (40%). Middle third: Supporting visual/icon (40%). Bottom third: CTA and logo (20%)",
    "alignment_rules": [
      "All text elements left-aligned within content area",
      "Visual elements centered horizontally",
      "Logo aligned to bottom-right corner",
      "Maintain 24px spacing between major elements"
    ]
  },
  "canva_instructions": {
    "template_type": "Start with blank 1080x1080 Instagram Post template",
    "element_structure": [
      "1. Background: White (#FFFFFF) with subtle grid overlay at 5% opacity",
      "2. Accent bar: 8px blue (#4A90E2) vertical line on left edge",
      "3. Main headline: 'AI Agents Transform Small Business' - Montserrat Bold 64pt, positioned top-center with 60px from top",
      "4. Icon/visual: Simple AI brain icon or chip graphic, 300x300px, centered, blue accent color",
      "5. Supporting text: Key benefit statement - Inter Regular 20pt, centered below visual",
      "6. CTA label: 'Learn More' in rounded rectangle, bottom-center",
      "7. Logo: Bottom-right corner, 80x80px, 40px margins"
    ],
    "export_settings": "PNG, 1080x1080, high quality, RGB color mode",
    "optimization_tips": [
      "Use Canva's alignment guides to ensure perfect centering",
      "Apply subtle drop shadow (10% opacity, 4px blur) to headline for depth",
      "Keep visual elements simple - avoid detailed illustrations that don't scale",
      "Test thumbnail view before exporting - headline should be readable at 200px wide"
    ]
  }
}
```

### Example 2: Bold Carousel Design

**Input:**
```json
{
  "content_type": "carousel",
  "message": "5 ways AI saves time",
  "brand_voice": "bold",
  "complexity": "moderate"
}
```

**Output:**
```json
{
  "brand_system": {
    "brand_voice": "bold",
    "positioning": "Cutting-edge authority on AI innovation and business transformation",
    "consistency_guidelines": [
      "High contrast color blocks on every slide",
      "Large, oversized typography as visual element",
      "Consistent diagonal accent line across all slides",
      "Number indicators in top-right corner of each slide"
    ]
  },
  "typography": {
    "heading_primary": "Bebas Neue Bold, 80pt, line-height 1.1, color #FFFFFF or #1A1A2E",
    "heading_secondary": "League Spartan SemiBold, 36pt, line-height 1.2, color contrast to background",
    "body_text": "Lexend Regular, 24pt, line-height 1.5, color #2D3748 or #FFFFFF",
    "accent_text": "League Spartan Bold, 18pt, uppercase, letter-spacing 8%, color #FF6B6B",
    "accessibility_notes": [
      "White text on dark backgrounds: minimum 15:1 contrast",
      "Use heavy font weights for maximum impact and readability",
      "Avoid thin weights on colored backgrounds"
    ]
  },
  "color_system": {
    "primary_palette": ["#1A1A2E", "#FF6B6B"],
    "secondary_palette": ["#16213E", "#0F3460"],
    "accent_palette": ["#FFA500", "#00BFA5"],
    "wcag_compliance": "High contrast design exceeds WCAG AAA. White on dark navy (#1A1A2E): 16.8:1. Primary red (#FF6B6B) used only for accents and large text (3:1 on white for 18pt+)."
  },
  "layout": {
    "canvas_size": "1080x1080 per slide, 6 slides total",
    "grid_system": "Asymmetric layout with 2:1 ratio split",
    "margins": "40px all sides, 80px top for slide numbers",
    "visual_hierarchy": "Slide 1: 60% headline, 40% visual hook. Slides 2-6: 40% number/title, 60% content. Final slide: 50% CTA, 50% branding",
    "alignment_rules": [
      "Alternate left/right focus per slide for dynamic feel",
      "Diagonal accent line creates visual continuity",
      "Large numbers anchor each content slide",
      "Final CTA slide center-aligned for balance"
    ]
  },
  "canva_instructions": {
    "template_type": "Start with Instagram Carousel template, 1080x1080, 6 slides",
    "element_structure": [
      "Slide 1 (Cover): Dark navy background, oversized white headline '5 WAYS AI SAVES TIME', red accent diagonal slash, subtle tech pattern overlay, '→ Swipe' indicator bottom-right",
      "Slides 2-6 (Content): Alternating color blocks (navy/dark blue), large number (1-5) in accent color top-left, headline in white, 2-3 bullet points in lighter text, small icon representing each point, slide number top-right (2/6, 3/6, etc.)",
      "Slide 6 (CTA): Return to cover style, 'READY TO TRANSFORM?' headline, 'Follow for more AI tips' subtext, social handle, logo bottom-center"
    ],
    "export_settings": "PNG, 1080x1080 per slide, high quality, flatten all layers",
    "optimization_tips": [
      "Create slide 2 template, then duplicate for slides 3-6 to maintain consistency",
      "Use Canva's color palette tool to save brand colors",
      "Export all slides at once using 'Download' → 'All pages'",
      "Keep slide count to 5-7 for optimal engagement (LinkedIn users rarely swipe past 7)"
    ]
  }
}
```

### Example 3: Minimal Stat Card

**Input:**
```json
{
  "content_type": "stat_card",
  "message": "70% productivity increase",
  "brand_voice": "minimal",
  "complexity": "simple"
}
```

**Output:**
```json
{
  "brand_system": {
    "brand_voice": "minimal",
    "positioning": "Refined thought leader focused on data-driven business insights",
    "consistency_guidelines": [
      "Monochrome palette with single accent color",
      "Extreme white space - 40% of canvas empty",
      "Single visual focus per design",
      "Light font weights for sophisticated feel"
    ]
  },
  "typography": {
    "heading_primary": "Inter Light, 120pt, line-height 1.0, color #1A1A2E",
    "heading_secondary": "Inter Regular, 28pt, line-height 1.4, color #4A5568",
    "body_text": "Inter Light, 18pt, line-height 1.6, color #718096",
    "accent_text": "Inter Medium, 14pt, uppercase, letter-spacing 10%, color #4A90E2",
    "accessibility_notes": [
      "Despite light weights, large scale maintains readability",
      "Primary stat (120pt) readable at any size",
      "Supporting text at 18pt minimum meets accessibility standards",
      "High contrast between text and background compensates for light weights"
    ]
  },
  "color_system": {
    "primary_palette": ["#FFFFFF", "#1A1A2E"],
    "secondary_palette": ["#F7FAFC", "#E2E8F0"],
    "accent_palette": ["#4A90E2"],
    "wcag_compliance": "Minimal design prioritizes maximum contrast. Dark text on white: 19:1+ ratio. Single blue accent used sparingly for labels only, never for critical information."
  },
  "layout": {
    "canvas_size": "1080x1080",
    "grid_system": "Simple center-aligned layout, no complex grid",
    "margins": "120px all sides - maximum breathing room",
    "visual_hierarchy": "Centered composition: 70% dominant stat, 20% supporting context, 10% branding",
    "alignment_rules": [
      "Everything center-aligned vertically and horizontally",
      "Equal margins create perfect balance",
      "Minimal elements maintain focus",
      "Logo minimal and subtle"
    ]
  },
  "canva_instructions": {
    "template_type": "Start with blank 1080x1080 canvas",
    "element_structure": [
      "1. Background: Pure white (#FFFFFF)",
      "2. Main stat: '70%' - Inter Light 120pt, dark navy, perfectly centered",
      "3. Dividing line: 2px horizontal line, 200px wide, blue accent, centered below stat",
      "4. Supporting text: 'Productivity Increase' - Inter Regular 28pt, medium gray, centered below line",
      "5. Context label: 'WITH AI AGENTS' - Inter Medium 14pt, uppercase, blue, small, bottom-center",
      "6. Minimal logo or wordmark: Bottom-right corner, 60px size, low opacity (30%)"
    ],
    "export_settings": "PNG, 1080x1080, high quality, white background",
    "optimization_tips": [
      "Less is more - resist adding decorative elements",
      "Use Canva's spacing tool to ensure perfect centering",
      "Large text at light weight creates elegant contrast",
      "Test in grayscale - should still have clear hierarchy",
      "Export with maximum quality to preserve light font rendering"
    ]
  }
}
```

## Success Criteria

A successful design optimization should deliver:

- **Brand Alignment:** Design matches specified brand voice and industry context
- **Accessibility:** All text meets WCAG AA contrast standards (4.5:1 minimum)
- **Visual Hierarchy:** Clear primary, secondary, tertiary element distinction
- **Mobile Readability:** Design readable at thumbnail size (200px wide)
- **Canva Feasibility:** All recommendations executable in Canva
- **Professional Quality:** Design follows established design principles
- **Engagement Optimization:** Layout optimized for LinkedIn feed performance
- **Consistency:** Repeatable system for building design series

### Quality Checklist

Before delivering design specifications:

- [ ] Color contrast ratios calculated and compliant
- [ ] Typography scale is proportional and readable
- [ ] Layout includes specific measurements (not vague descriptions)
- [ ] Canva instructions are step-by-step actionable
- [ ] Brand voice consistently reflected throughout
- [ ] Mobile readability considered and optimized
- [ ] Export settings specified (format, size, quality)
- [ ] Visual hierarchy explicitly defined
- [ ] Accessibility notes included
- [ ] Examples demonstrate variety and quality

---

**Version:** 1.0  
**Last Updated:** 2026-06-21  
**Skill Type:** Design Specification  
**Dependencies:** None
