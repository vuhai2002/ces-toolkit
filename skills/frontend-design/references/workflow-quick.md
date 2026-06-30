# Quick Design Workflow

Rapid design creation with minimal planning overhead.

## Prerequisites
- Consult a UX/component pattern reference first

## Initial Research
Query a UX/component pattern reference across these domains:
- `<product-type>` in the product domain
- `<style-keywords>` in the style domain
- `<mood>` in the typography domain
- `<industry>` in the color domain

## Workflow Steps

### 1. Start Design Process
Use `ui-ux-designer` subagent directly:
- Skip extensive planning
- Move to implementation quickly
- Make design decisions on-the-fly

### 2. Implement
- Default to HTML/CSS/JS if unspecified
- Focus on core functionality
- Maintain quality despite speed

### 3. Generate Assets
Use a vision/multimodal model (e.g. Gemini/GPT-4o vision):
- Generate required visuals
- Verify quality quickly
- Use an image/media optimization tool (ffmpeg / ImageMagick / sharp) for adjustments

### 4. Report & Approve
- Summarize changes briefly
- Request user approval
- Update `./docs/design-guidelines.md` if approved

## When to Use
- Simple components
- Prototypes and MVPs
- Time-constrained projects
- Iterative exploration
- Single-page designs

## Quality Shortcuts
While moving fast, maintain:
- Semantic HTML
- CSS variables for consistency
- Basic accessibility
- Clean code structure

## Related
- `workflow-immersive.md` - For comprehensive designs
- `technical-overview.md` - Quick reference
