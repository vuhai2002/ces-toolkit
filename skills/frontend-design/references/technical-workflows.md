# Complete Workflow Examples

End-to-end pipeline examples for asset generation and analysis.

## Example 1: Hero Section (Complete Pipeline)

Steps 1-2 and 4 use a vision/multimodal model; steps 3 and 5 use an image/media optimization tool (ffmpeg / ImageMagick / sharp).

```
# 1. Generate hero image with design context
task: generate, aspect ratio: 16:9, output: docs/assets/hero-desert
prompt: "Minimalist desert landscape, warm beige sand dunes,
  soft morning light, serene and spacious, muted earth tones
  (tan, cream, soft ochre), clean composition for text overlay,
  sophisticated travel aesthetic, 16:9 cinematic"

# 2. Evaluate aesthetic quality
task: analyze, input: docs/assets/hero-desert.png, output: docs/assets/hero-evaluation.md
prompt: "Rate this image 1-10 for: visual appeal, color harmony,
  suitability for overlaying white text, professional quality.
  List any improvements needed."

# 3. If score >= 7/10, optimize for web
input: docs/assets/hero-desert.png, output: docs/assets/hero-desktop.webp, quality: 85

# 4. Generate mobile variant (9:16)
task: generate, aspect ratio: 9:16, output: docs/assets/hero-mobile
prompt: "Minimalist desert landscape, warm beige sand dunes,
  soft morning light, serene and spacious, muted earth tones
  (tan, cream, soft ochre), clean composition for text overlay,
  sophisticated travel aesthetic, 9:16 portrait"

# 5. Optimize mobile variant
input: docs/assets/hero-mobile.png, output: docs/assets/hero-mobile.webp, quality: 85
```

## Example 2: Extract, Generate, Analyze Loop

Run each step against a vision/multimodal model:

```
# 1. Extract design guidelines from inspiration
task: analyze, input: docs/inspiration/competitor-hero.png
output: docs/design-guidelines/competitor-analysis.md
prompt: "[use extraction prompt from extraction-prompts.md]"

# 2. Generate asset based on extracted guidelines
# (Review competitor-analysis.md for color palette, aesthetic)
task: generate, aspect ratio: 16:9, output: docs/assets/our-hero
prompt: "[craft prompt using extracted aesthetic and colors]"

# 3. Analyze our generated asset
task: analyze, input: docs/assets/our-hero.png
output: docs/assets/differentiation-analysis.md
prompt: "Compare to competitor design. Rate differentiation (1-10).
  Are we too similar or successfully distinct?"

# 4. Extract colors from our final asset for CSS
task: analyze, input: docs/assets/our-hero.png, output: docs/assets/color-palette.md
prompt: "[use color extraction prompt from visual-analysis-overview.md]"
```

## Example 3: A/B Test Assets

Run each step against a vision/multimodal model:

```
# Generate 2 design directions
task: generate (fast tier), aspect ratio: 16:9, output: docs/assets/variant-a
prompt: "Minimalist approach: [prompt]"

task: generate (fast tier), aspect ratio: 16:9, output: docs/assets/variant-b
prompt: "Bold approach: [prompt]"

# Compare variants
task: analyze, input: docs/assets/variant-a.png docs/assets/variant-b.png
output: docs/assets/ab-comparison.md
prompt: "A/B comparison for [target audience]:
  1. Attention capture
  2. Brand alignment
  3. Conversion potential
  Recommend which to test."

# Generate production version of winner
task: generate (standard tier), aspect ratio: 16:9, output: docs/assets/final-hero
prompt: "[winning approach prompt]"
```

## Batch Analysis for Rapid Iteration

Run against a vision/multimodal model:

```
# Generate 3 variations with the fast model tier
#   for each i in 1..3:
#     task: generate, prompt: "[prompt with variation-i twist]",
#     output: docs/assets/var-i, aspect ratio: 16:9

# Batch analyze all variations
task: analyze, input: docs/assets/var-*.png, output: docs/assets/batch-analysis.md
prompt: "Rank these variations 1-3 with scores. Identify winner."
```
