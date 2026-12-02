# EkLink landing page rebuild

## Goal
Replace the fragile fixed-size Figma iframe with a responsive, accessible landing page that follows the supplied EkLink frame: warm paper background, expressive Bricolage Grotesque headings, DM Sans body copy, lavender CTAs, rounded editorial cards, and smooth section navigation.

## Design direction
- **Design movement:** editorial product-launch page with playful Swiss-grid discipline.
- **Core principles:** generous rhythm, asymmetric card compositions, high-contrast typography, and clear conversion paths.
- **Color philosophy:** the warm paper background keeps the page tactile; near-black ink provides editorial contrast; lavender owns the brand; rose, blue, orange, and lilac gradients separate product stories.
- **Layout paradigm:** a centered 1200px reading rail with wide breathing room, alternating split feature panels, and responsive single-column fallbacks rather than a fixed canvas.
- **Signature elements:** oversized two-line headlines, pill-shaped actions, and soft-gradient product cards with phone mockups.
- **Interaction philosophy:** navigation and CTAs scroll predictably, FAQs disclose inline, mobile navigation stays compact, and reveal motion is subtle and optional.
- **Typography:** Bricolage Grotesque 800 for display headlines and labels; DM Sans for readable supporting copy.
- **Brand essence:** a digital business card that turns introductions into an organized, actionable network. Personality: direct, warm, capable.

## Implementation
- Keep the existing local WebP assets and reference them with relative URLs.
- Rebuild the page with semantic HTML sections and reusable CSS patterns.
- Use CSS grid/flex and clamp-based sizing so desktop, tablet, and mobile stay aligned.
- Use a small vanilla JS layer for mobile navigation, smooth scrolling, FAQ state, active section highlighting, and reveal-on-scroll.
- Preserve the existing Vercel static configuration; no build step or external runtime is required.
