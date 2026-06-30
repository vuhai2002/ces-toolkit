# Advanced Analysis Techniques

Advanced strategies for visual analysis and testing.

## Batch Analysis for Rapid Iteration

Analyze multiple generations simultaneously with a vision/multimodal model:

```
# Generate 3 variations with the fast model tier
#   for each i in 1..3:
#     task: generate, prompt: "[prompt with variation-i twist]",
#     output: docs/assets/var-i, aspect ratio: 16:9

# Batch analyze all variations
input: docs/assets/var-*.png
task: analyze
output: docs/assets/batch-analysis.md
prompt: "Rank these variations 1-3 with scores. Identify winner."
```

## Contextual Testing

Test assets in actual UI context:

1. **Mock up UI overlay** (use design tool or code)
2. **Capture screenshot** of asset with real UI elements
3. **Analyze integrated version** for readability, hierarchy, contrast

```
# After creating mockup with UI overlay, run against a vision/multimodal model
input: docs/assets/hero-mockup-with-ui.png
task: analyze
output: docs/assets/ui-integration-test.md
prompt: "Evaluate this hero section with actual UI:
1. Headline readability over image
2. CTA button visibility and contrast
3. Navigation bar integration
4. Overall visual hierarchy effectiveness
Provide WCAG contrast ratio estimates."
```

## A/B Testing Analysis

Compare design directions objectively:

```
# Run against a vision/multimodal model
input: docs/assets/design-a.png docs/assets/design-b.png
task: analyze
output: docs/assets/ab-test-analysis.md
prompt: "A/B test analysis:

Design A: [minimalist approach]
Design B: [maximalist approach]

Compare for:
1. User attention capture (first 3 seconds)
2. Information hierarchy clarity
3. Emotional impact and brand perception
4. Conversion optimization potential
5. Target audience alignment ([describe audience])

Recommend which to A/B test in production and why."
```

## Iteration Strategy

When score < 6/10:

1. **Identify top 3 weaknesses** from analysis
2. **Address each in refined prompt**
3. **Regenerate with fast model** first
4. **Re-analyze before committing** to standard model
5. **Iterate until score ≥ 7/10**

Example (run against a vision/multimodal model):
```
# First attempt scores 5/10 - "colors too muted, composition unbalanced"

# Refine prompt addressing specific issues
task: generate (fast tier), output: docs/assets/hero-v2
prompt: "[original prompt] + vibrant saturated colors, dynamic diagonal composition"

# Re-analyze
task: analyze, input: docs/assets/hero-v2.png, output: docs/assets/analysis-v2.md
prompt: "[same evaluation criteria]"
```

## Documentation Strategy

Save analysis reports for design system documentation:

```
docs/
  assets/
    hero-image.png
    hero-analysis.md       # Analysis report
    hero-color-palette.md  # Extracted colors
  design-guidelines/
    asset-usage.md         # Guidelines derived from analysis
```
