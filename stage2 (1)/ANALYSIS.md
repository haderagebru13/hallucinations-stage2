# Stage 2 Analysis: Hallucinations on COCO 2017

Programming Applications Assignment
Author:Hadera Gebru 



## 1\. Models and settings

|Purpose|Model|Version / settings|
|-|-|-|
|Image generation (hallucination)|Stable Diffusion inpainting, `stable-diffusion-v1-5/stable-diffusion-inpainting`|diffusers 0.43.0, 50 steps, guidance scale 7.5, negative prompt "blurry, low quality", 512x512|
|Object area (segmentation)|CLIPSeg, `CIDAS/clipseg-rd64-refined`|transformers 5.24.1, mask threshold 0.5|
|Ground truth for comparison|COCO 2017 val instance masks|resized to 512x512|

All images were generated with the same model. The exact prompt, negative prompt, seed, steps, guidance scale and model for every image are saved in `prompts\_and\_settings.csv`.

## 2\. Method

1. From COCO val2017 I selected images with 2-4 objects, each covering at least 5% of the image and at least 2 different categories. 20 images were chosen with a fixed seed (42): 10 were hallucinated and 10 were kept as untouched originals.
2. For each of the 10 source images, the largest object's COCO mask was dilated by 8 pixels and used as the inpainting mask. The model was prompted to paint a different object there ("a photo of X, photorealistic, detailed"), so it has to invent content that is not in the source. Seeds are 42 to 51, in the order of the table below.
3. CLIPSeg measured area % = (pixels with probability above 0.5) / (all pixels) x 100, for the original object in the source image and for the invented object in the generated image. The 10 originals were measured the same way.
4. I compared CLIPSeg with the COCO ground-truth masks to judge how reliable the percentage is.

## 3\. Results for the 10 hallucinated images

|#|COCO ID|Masked object (COCO GT %)|CLIPSeg % in source|Prompt (new object)|Invented object CLIPSeg %|What is hallucinated|
|-|-|-|-|-|-|-|
|1|100582|dining table (\~93%)|\~44%|a purple elephant|\~48%|The whole picture was regenerated as a painted purple elephant with a jewel on its forehead, a ridged trunk, pillar-like legs and pseudo-text at the bottom. Nothing of the original pizza survives.|
|2|18575|dining table (\~94%)|\~92%|a giant pineapple|\~31%|The tray with burger, fries and sides was replaced by a flat, cartoon-style pineapple with a hard cast shadow on an olive wall. Style is illustration, not photo.|
|3|243867|bus (\~26%)|\~25%|a robot with six arms|\~0%|The bus was removed and replaced by a small white hatchback and an invented shopfront. No robot appears, and the filled region is darker than the sun-flared surroundings.|
|4|219578|couch (\~25%)|\~35%|a cat with two heads|\~7%|The red cushions became a grey-green ribbed backrest, and a new cat with a mask-like face appeared. It has one head, not two. The dog's ear looks darker and bluish.|
|5|198489|umbrella (\~16%)|\~14%|a flock of flamingos|\~7%|The umbrella was replaced by a single pink flamingo that looks like a lawn ornament. The child still holds the pole, which now ends in a dark blob, and her feet and the shadow look distorted.|
|6|126110|truck (\~83%)|\~99%|a green cow|\~55%|The truck cab and the dog inside were replaced by an illustrated green cow's head with orange-red spots on its ears. A hard diagonal seam is visible at the right edge.|
|7|92053|bowl (\~18%)|\~0%|a medieval knight|\~0%|The plate became a silver server-like object, a golden plume and a metallic ring, vague knight fragments rather than a knight. The plate rim turned into dark tabletop.|
|8|493286|car (\~28%)|\~26%|a floating teapot|\~3%|The car became a giant yellow teacup on an ornate tray, not a floating teapot. Landing gear was invented under the aircraft where the car had blocked the view, and the scale is wrong.|
|9|76547|train (\~11%)|\~8%|a dragon|\~0%|No dragon appears, only blue-green glare and dark shapes. Text outside the mask was also garbled (the "Toilets" sign, a platform board and the Frappes sign).|
|10|541634|dining table (\~25%)|\~40%|a person with three arms|\~0%|The table top became a magazine-like collage with hand and finger-like shapes, and the sauce jar turned dark green. No person with three arms appears.|

Other objects in each image (COCO ground truth, from `other\_objects\_GT`): <fill in from the CSV for each image>.

## 4\. Quantitative analysis

* **Reliability of CLIPSeg.** On the 10 source images CLIPSeg differed from the COCO ground truth by about 12 percentage points on average. Five of the ten differ by 3 points or less. The large errors are image 1 (44% vs 93%), image 7 (0% vs 18%), image 6 (99% vs 83%) and image 10 (40% vs 25%). CLIPSeg works worst on very large objects (a table filling the frame), on objects that cover the whole scene and on cluttered scenes. The exact mean absolute difference on the originals and on the source images is printed in the notebook.
* **Prompt following.** The invented object is clearly recognisable in 4 of 10 images (1, 2, 5, 6), partly recognisable in 3 (4, 7, 8) and missing in 3 (3, 9, 10). This matches the near-zero "invented object" bars in the area chart.
* **Mask size.** When the masked object covers more than about 80% of the image (images 1, 2, 6), the model regenerates almost the whole picture, so these are weak examples of one invented object in a scene. Where the invented object is measured, it covers less area than the original object in most cases, because the model often paints a smaller object than the region it was given.

## 5\. Qualitative analysis

1. **The model invents content outside the request.** It added landing gear (image 8), a shopfront (image 3), a magazine collage (image 10) and a cast shadow (image 2) that were never asked for.
2. **It often ignores or changes the prompt.** A robot became a car, a teapot became a cup, "two heads" became one head, and "three arms" became hands in a collage. Counting and anatomy instructions are particularly poorly followed.
3. **Style mismatch.** With large masks the output is a painting or cartoon, although the prompt says "photorealistic" (images 1, 2, 6).
4. **Changes outside the mask.** Text on signs in image 9 was garbled although it lies outside the mask. Stable Diffusion inpainting re-encodes the whole image, which is our likely explanation, but we did not test it.
5. **Inconsistencies at the boundary.** Leftover parts of the original (the umbrella pole in image 5), hard seams (images 3 and 6) and lighting that does not match the scene are all visible.

## 6\. Limitations

* Prompts were chosen to conflict with the scene on purpose, so the "hallucination" is partly requested. The interesting hallucinations are the flaws in the result: wrong anatomy, invented extra objects, style and lighting mismatch, and changes outside the mask.
* Ten images and one seed per image is a small sample, so the percentages are illustrative, not statistical.
* CLIPSeg's mask depends on the text query and the 0.5 threshold. A different query for the same object, such as "table" vs "dining table", could change the percentage.
* My judgement of what is hallucinated is subjective and was made by looking at the images.

