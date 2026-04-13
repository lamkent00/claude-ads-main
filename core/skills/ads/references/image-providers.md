# Image Generation Providers

<!-- Updated: 2026-04-01 -->
<!-- Used by: ads-generate, ads-photoshoot, visual-designer specialist role -->

## Provider Contract

Image generation is adapter-provided. Core workflows should request images through the
host runtime's configured image generation tool when one exists, or through the
portable fallback script at `core/skills/ads/scripts/generate_image.py`.

The provider must return enough metadata to support validation:
- output file path
- provider name and model
- width and height
- requested aspect ratio or exact size
- prompt or prompt identifier
- error message when generation fails

## Supported Fallback Providers

The fallback script supports these providers through environment variables:

| Provider | Required key | Default model | Notes |
|----------|--------------|---------------|-------|
| Gemini | `GOOGLE_API_KEY` | `gemini-2.5-flash-image` | Default provider in the script |
| OpenAI | `OPENAI_API_KEY` | `gpt-image-1` | Maps requested ratios to supported image sizes |
| Stability AI | `STABILITY_API_KEY` | `stable-diffusion-3.5-large` | Uses nearest supported aspect ratio |
| Replicate | `REPLICATE_API_TOKEN` | `black-forest-labs/flux-1.1-pro` | Downloads generated image output |

Set `ADS_IMAGE_PROVIDER` to choose a fallback provider. Adapter-specific providers
can override this reference as long as they preserve the same validation and cost
reporting expectations.

## Aspect Ratios

| Ratio | Dimensions | Platform Use |
|-------|------------|--------------|
| 1:1 | 1080x1080 | Meta Feed, LinkedIn, Carousel |
| 4:5 | 1080x1350 | Meta Feed preferred, Instagram |
| 9:16 | 1080x1920 | TikTok, Reels, Shorts, Stories |
| 16:9 | 1920x1080 | YouTube, Google Display, LinkedIn |
| 1.91:1 | 1200x628 | Google PMax, LinkedIn landscape |
| 4:1 | 1200x300 | Google logo landscape and banners |
| 21:9 | 2520x1080 | Ultra-wide banners |

If a provider does not support a requested ratio natively, generate the closest
supported ratio and flag any crop or resize requirement in the output artifact.

## Prompt Requirements

Every generated ad creative prompt should include:
1. Subject: physical details, product, person, UI, or scene.
2. Action: what the subject is doing or the state being shown.
3. Context: environment, use case, season, or target audience situation.
4. Composition: aspect ratio, safe zones, focal area, and copy-safe negative space.
5. Style: brand voice, palette, lighting, texture, and production quality.

When `brand-profile.json` includes screenshots or visual style notes, pass them as
reference material if the adapter provider supports reference-guided generation.
If not supported, convert the visual cues into text prompt constraints and lower
the confidence of brand fidelity.

## Cost Reporting

If the provider exposes cost or token/image pricing, include it in the generation
summary. If not available, report `cost: unknown` rather than estimating without
a current pricing source.

## Error Reference

| Error | Cause | Fix |
|-------|-------|-----|
| Provider not configured | Required API key or adapter tool is missing | Ask for provider setup or fall back to a configured provider |
| IMAGE_SAFETY | Safety filter triggered | Rephrase; use abstraction or compliant framing |
| 429 Too Many Requests | Rate limit | Retry with exponential backoff or reduce batch size |
| FAILED_PRECONDITION | Billing or account access missing | Ask user to enable provider billing/access |
| Invalid dimensions | Provider does not support requested ratio | Use closest ratio and flag resize/crop requirement |



