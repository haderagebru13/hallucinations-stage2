# Stage 2 - Hallucinations on COCO 2017

- Dataset: COCO 2017 val (images with 2-4 objects covering >=5% of the image each)
- Hallucination model: stable-diffusion-v1-5/stable-diffusion-inpainting (diffusers 0.43.0), Stable Diffusion inpainting
- Segmentation/area %: CIDAS/clipseg-rd64-refined (CLIPSeg, threshold 0.5), cross-checked with COCO masks
- sources/: 10 original images that were modified; originals/: 10 untouched images; generated/: 10 hallucinated images
- prompts_and_settings.csv: exact prompt, negative prompt, seed, steps, guidance, and model for every generated image
- analysis_hallucinated.csv / analysis_originals.csv: area percentages and notes
- Authors: <Hadera Gebru>
- The exact model, prompt, seed and settings for each generated image are in prompts_and_settings.csv
