# Extract Design Guidelines from Existing Assets

Reverse-engineer design principles from existing images or videos to establish design guidelines.

## Purpose

- Analyze competitor designs to understand their approach
- Extract design systems from inspiration screenshots
- Learn from high-quality design examples
- Create documented guidelines based on visual analysis
- Establish consistent aesthetic direction from references

## Use Cases

- Analyzing competitor websites or apps
- Learning from inspiration galleries (Dribbble, Awwwards, Mobbin)
- Extracting design systems from brand materials
- Reverse-engineering successful interfaces
- Creating design documentation from visual references

## Quick Workflows

Run each workflow against a vision/multimodal model (e.g. Gemini/GPT-4o vision).

### Single Image Analysis
```
input: docs/inspiration/reference-design.png
task: analyze
output: docs/design-guidelines/extracted-design-system.md
prompt: "[see extraction-prompts.md for detailed prompt]"
```

### Multi-Screen System Extraction
```
input: docs/inspiration/home.png docs/inspiration/about.png
task: analyze
output: docs/design-guidelines/complete-design-system.md
prompt: "[see extraction-prompts.md for multi-screen prompt]"
```

### Video Motion Analysis
```
input: docs/inspiration/interaction-demo.mp4
task: analyze
output: docs/design-guidelines/motion-system.md
prompt: "[see extraction-prompts.md for motion prompt]"
```

### Competitive Analysis
```
input: competitor-a.png competitor-b.png competitor-c.png
task: analyze
output: docs/design-guidelines/competitive-analysis.md
prompt: "[see extraction-prompts.md for competitive prompt]"
```

## Detailed References

- `extraction-prompts.md` - All extraction prompt templates
- `extraction-best-practices.md` - Capture quality, analysis tips
- `extraction-output-templates.md` - Documentation formats

## Integration

After extraction, use guidelines with `asset-generation.md` for generating design-aligned visual assets.
