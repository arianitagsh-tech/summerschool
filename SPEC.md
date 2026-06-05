# AI Albania - Website Specification

## 1. Project Overview

- **Project Name**: Mëso rreth AI (Learn about AI)
- **Type**: Single-page informational website
- **Core Functionality**: Educational website in Albanian explaining artificial intelligence, its uses, safety, and how to leverage it
- **Target Users**: Albanian speakers interested in learning about AI

## 2. UI/UX Specification

### Layout Structure
- Single-page design with smooth scroll navigation
- Fixed navigation bar at top
- Hero section with big title
- 7 content sections (one per topic)
- Footer with credits

### Visual Design

**Color Palette**
- Primary: `#0f172a` (deep navy - background)
- Secondary: `#1e293b` (slate - cards/sections)
- Accent: `#06b6d4` (cyan - highlights, links)
- Accent Secondary: `#8b5cf6` (violet - secondary accents)
- Text Primary: `#f1f5f9` (light gray)
- Text Secondary: `#94a3b8` (muted gray)

**Typography**
- Headings: "Playfair Display", serif (elegant, distinctive)
- Body: "DM Sans", sans-serif (clean, modern)
- Title size: 4rem (hero), 2.5rem (section titles)
- Body: 1.1rem

**Spacing**
- Section padding: 80px vertical
- Card padding: 24px
- Max content width: 1100px

**Visual Effects**
- Subtle gradient backgrounds on sections
- Cards with soft glow on hover
- Smooth scroll behavior
- Fade-in animations on scroll
- Floating particles/dots background animation

### Components
- **Navigation**: Fixed top bar with anchor links, glass-morphism effect
- **Hero**: Large centered title with animated subtitle
- **Section Cards**: Rounded corners, subtle border, hover lift effect
- **Topic Tags**: Small colored pills for categorization
- **Footer**: Simple centered footer

## 3. Functionality Specification

### Core Features
1. **Smooth scrolling navigation** - Click nav links to scroll to sections
2. **Scroll animations** - Elements fade in as they enter viewport
3. **Responsive design** - Works on mobile and desktop
4. **Interactive cards** - Hover effects on content cards

### Content Sections (in Albanian)

1. **Prompts** (Promptet)
   - What are prompts
   - How to write effective prompts
   - Examples

2. **Safe Usage** (Përdorimi i Sigurt)
   - Privacy tips
   - Critical thinking
   - Limitations of AI

3. **Where AI is Used** (Ku Përdoret AI)
   - Healthcare, Education, Business, Creative industries

4. **AI News** (Lajme rreth AI)
   - Recent developments
   - Key trends

5. **Learning from AI** (Të Mësosh me AI)
   - How to use AI as a learning tool
   - Best practices

6. **How AI is Trained** (Si Trajnonet AI)
   - Data collection
   - Machine learning basics
   - Training process

7. **AI for Web Development** (AI për Zhvillimin e Web)
   - Code generation
   - UI/UX assistance
   - Tools and resources

## 4. Acceptance Criteria

- [ ] Hero title says "Mëso rreth AI" prominently
- [ ] All 7 sections are present with Albanian content
- [ ] Navigation works and scrolls to correct sections
- [ ] Page is responsive (mobile-friendly)
- [ ] Animations are smooth
- [ ] Colors match specification
- [ ] Fonts load correctly
