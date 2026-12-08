# Ideogram 4.6 preview

![Ideogram 4.6 kitchen photograph with reference inset](images/hero/nova_kitchen_reference.png)


## Contents

- [Overview](#overview)
- [Big Picture Stuff](#big-picture-stuff)
- [Technical Stuff](#technical-stuff)
- [Overall Thoughts](#overall-thoughts)
- [Get My Prompts](#get-my-prompts)
- [Text to image](#text-to-image)
- [Reference and edit examples](#reference-and-edit-examples)

## Overview

I was extremely pleased to be offered the chance to try out [Ideogram 4.6](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) before release.

(I have no idea WHY I was offered the chance; I pretty much just whine on Reddit these days, but hey! If I'm in, I'm in.)

I had a great time testing the new model, comparing it to Ideogram 4.0 (and Qwen 2.1, Minimax H3 Image, etc.). The model is MUCH improved even without considering the edit/reference support that's now baked in.

On top of the model quality itself, the Ideogram team ACTUALLY listened to community feedback and made some key improvements that I'll touch on. 

Below are my general thoughts on the new model and some of my better limited test results. I'm not the most creative guy in the AI image gen space, but I had a lot of fun. 

I did no seed hunting/cherry picking on any of these (that I can think of; a couple of tests tried both seed 0 and seed 1, but that's about it). Ideogram did not pay me or have access to this writeup before publishing.

On to the new model!

## Big Picture Stuff

### Censorship and Safety

This was one of the first things I noted/tested (mostly by discovering it by accident because the model DIDN'T get in my way) because I figure the first questions are going to be about it.

Ideogram 4.0 was HARD censored as most of us know. As in baked-into-the-model censored. It was so bad it caused problems even in entirely safe-for-work generations. Plain text prompt too short? Censored. JSON prompt doesn't have enough individual elements in it, even if it has absolutely nothing NSFW about it? Censored. So not only was the model rigidly enforcing its idea of safety, but it had bugs that caused even benign prompts to fail. 

But aside from the bugs, I don't like censorship.

I know people do bad things, but I remain of the opinion that enforced censorship is the wrong solution. 

**I was VERY pleased to find that Ideogram 4.6 handles things VERY differently.**

The model itself is not censored directly. It was trained like most modern models seem to be. Some anatomy is trained fine, but the stuff that would bump a movie from an R rating to an X just isn't trained, so you get Barbie/Ken doll-like outputs. That's enough. LoRA creators can take it from there.

**But: safety IS important, especially in commercial applications, and Ideogram delivered on that, too.**

Their python inference pipeline is integrated with [Hive](https://thehive.ai/), a service that handles content classification. In this case, IF YOU ENABLE HIVE (with the appropriate API keys), it will screen the prompt, the inputs, and the outputs for unsafe content. 

That makes it optional and opt IN. If a business (or anyone else) needs the safety screen, it's available. If not, it's not in the way.

*THAT'S the way to do it.*

### License

This isn't something I typically care about because I don't do anything commercial with AI image generation, but I'm still happy with the direction they went.

The model weights fall under a license that allows non-commercial use AND commercial use if your revenue is under US $1 million (apart from offering the model as an API or hosting service). If your revenue exceeds $1M, a) congratulations you unicorn you, and b) get a damned commercial license. 

These companies have to make money to survive. This is a reasonable way to ensure that if another company is profiting heavily off of Ideogram's work, they have legal recourse to get a piece of it. But for 99% of us, it's open and free to use. 

That'll do.

## Technical Stuff

### No More Dual Model Setup

With Ideogram 4.0, the diffusion model was split into the base (conditional?) and an unconditional model. 

It worked, but it made workflows more complex, LoRAs had to be applied to both models to be fully effective, etc.

Great news in Ideogram 4.6: that's a thing of the past. 

### JSON Prompting vs Plain English

The JSON prompting was one of the best things Ideogram 4.0 introduced to AI image generation. 

It was also a pain in the ass if you just wanted a `picture of a cat riding a bike`.

Great news again for Ideogram 4.6: the JSON prompting seems to be even better (and fully compatible with 4.0 prompts), but **plain English prompting just works**, even for short prompts.

I get the control I want when I need it with JSON, and I can write freeform plain English when I don't. Perfection.

### Resolution

The model was trained at resolutions up to 4096x4096.

That means it can handle high resolution really well. 

It also means that SUPER low resolution DOESN'T work as well.

I recommend sticking to 2 megapixel resolution minimum. I've tested up to 10 megapixels (see below) to great effect, and others have gone much higher. 

### Style and Rigidity

One of my issues with Ideogram 4.0 was how rigid it seemed to be when it came to style. 

(For reference, I pretty much stick to photographic imagery, and I usually prefer candid/amateur photography vs studio-quality-perfect-lighting stuff).

Ideogram 4.6 is MUCH less rigid. Even subtle tweaks to the language (studio vs candid, Kodak Portra vs Cinestill film stock, high quality photo in low lighting vs amateur quality noisy photo in low lighting) make big, beautiful differences in the result. 

A HUGE improvement.

### Editing and Reference Images

This was the biggest change in 4.6. The model now natively supports image editing and images-as-references.

Basic edits work perfectly with little to no pixel drift outside the specific edits, supported by a "snapback" feature built into the pipeline.

Chained edits should work just as well (feeding one edited image into the next edit) with that same snapback feature helping to prevent drift outside the edits. Note that I didn't test this myself, but I've seen good results from others.

And reference based generation works very, very well (with caveats, see below).

For those that may not have experienced it with other models, reference based generation is using the input image or images as references rather than editing the starting image directly. Think three images of different characters that you can then render into a completely new scene. Or effortless characters swaps (`replace the man riding the unicycle in image 1 with the man in image 2`).

It works very, very well. 

VERY impressed with the editing capabilities in Ideogram 4.6.

### Problems

The only real issue I had was with lower resolution input images, especially the first image (which, by default, determines the resolution of the output image).

With lower res inputs, specifically for a character in my case, identity drifted a lot more and I sometimes got garbled outputs. 

AI upscaling seems like the best solution here, but I also got better results in Comfy by just slapping a "Scale Image to Total Pixels" node, set to my desired output resolution, between my image loader and the conditioning node. 

Not a huge issue (it's my fault for using low res inputs in a high res-trained model), definitely not a deal breaker. Just need to rework that dataset.

Additionally, SOME of my outputs end up with a pretty "crunchy"/oversharpened look that can be a little strong. I imagine style loras or even just sampler/scheduler tuning will help address those few cases.

## Overall Thoughts

Ideogram 4.6 is an impressive, fun model to work with so far. The team REALLY listened to and incorporated the feedback from Ideogram 4.0, and it shows.

The image quality is outstanding, the style is much more malleable, the editing is impressive and just works. 

We'll see how well it trains with LoRAs, but I'm very, very happy with what we've got here.

Many many thanks to Ideogram for letting me take a crack at it and to my fellow testers for ideas, early Comfy integrations, and feedback.

Now on to the examples!

## Get My Prompts

Most of the prompts I used to test with (or substantially similar prompts) are in the [Ideogram Testing](IdeogramTesting.json) JSON file to be imported into my [Comfy Prompt Picker](https://github.com/whatsthisaithing/comfy-prompt-picker) custom node.

## Text to image

My t2i tests were pretty basic. I focused mainly on comparing 4.6 to 4.0. Very happy with these results.

### Museum portrait

A portrait of a woman in a modern art museum. High quality professional photo. Soft, even studio lighting.

The 4.0 style is pretty obvious here. The 4.6 look is much more neutral and prompt-adherent to me. 

<table>
<tr>
<td width="50%" align="center" valign="top">
<a href="images/t2i/4.6/museum_portrait.png"><img src="images/t2i/4.6/museum_portrait.png" alt="Museum portrait — Ideogram 4.6" width="100%"></a><br>
<strong>Ideogram 4.6</strong><br>
<a href="images/t2i/4.6/museum_portrait.png">Full resolution · 832 × 1248</a>
</td>
<td width="50%" align="center" valign="top">
<a href="images/t2i/4.0/museum_portrait.png"><img src="images/t2i/4.0/museum_portrait.png" alt="Museum portrait — Ideogram 4.0" width="100%"></a><br>
<strong>Ideogram 4.0</strong><br>
<a href="images/t2i/4.0/museum_portrait.png">Full resolution · 848 × 1264</a>
</td>
</tr>
</table>

### Age ranges

Basic prompt showing a person at 20, 40, 60, and 80 years old. Not a huge difference between the models, but 4.6 was definitely more coherent and actually seemed like it was drawing the same person at different ages.

#### Woman

<table>
<tr>
<td width="50%" align="center" valign="top">
<a href="images/t2i/4.6/age_female.png"><img src="images/t2i/4.6/age_female.png" alt="Woman at four ages — Ideogram 4.6" width="100%"></a><br>
<strong>Ideogram 4.6</strong><br>
<a href="images/t2i/4.6/age_female.png">Full resolution · 1248 × 832</a>
</td>
<td width="50%" align="center" valign="top">
<a href="images/t2i/4.0/age_female.png"><img src="images/t2i/4.0/age_female.png" alt="Woman at four ages — Ideogram 4.0" width="100%"></a><br>
<strong>Ideogram 4.0</strong><br>
<a href="images/t2i/4.0/age_female.png">Full resolution · 1264 × 848</a>
</td>
</tr>
</table>

#### Man

<table>
<tr>
<td width="50%" align="center" valign="top">
<a href="images/t2i/4.6/age_male.png"><img src="images/t2i/4.6/age_male.png" alt="Man at four ages — Ideogram 4.6" width="100%"></a><br>
<strong>Ideogram 4.6</strong><br>
<a href="images/t2i/4.6/age_male.png">Full resolution · 1248 × 832</a>
</td>
<td width="50%" align="center" valign="top">
<a href="images/t2i/4.0/age_male.png"><img src="images/t2i/4.0/age_male.png" alt="Man at four ages — Ideogram 4.0" width="100%"></a><br>
<strong>Ideogram 4.0</strong><br>
<a href="images/t2i/4.0/age_male.png">Full resolution · 1264 × 848</a>
</td>
</tr>
</table>

### Style comparisons

The same scene rendered with different aesthetic directions. 

4.0 straight up ignored the black and white direction. 4.6 mostly got it, but I left "yellow dress" in the prompt, so it gave me the "pop of color" result. 

Left to right: **black-and-white**, **CineStill / neon**, and **Kodak Portra / warm film**. These labels describe the requested styles; the outputs show how each model interpreted them.

![Three film style prompts rendered by Ideogram 4.6](images/t2i/comparisons/styles-4.6.png)

*Ideogram 4.6 — black-and-white, CineStill / neon, and Kodak Portra / warm film.*

![Three film style prompts rendered by Ideogram 4.0](images/t2i/comparisons/styles-4.0.png)

*Ideogram 4.0 — black-and-white, CineStill / neon, and Kodak Portra / warm film.*

#### Full-resolution style images

| Requested style | Ideogram 4.6 | Ideogram 4.0 |
| --- | --- | --- |
| Black-and-white prompt | [Original · 832 × 1248](images/t2i/4.6/styles_bw.png) | [Original · 848 × 1264](images/t2i/4.0/styles_bw.png) |
| CineStill / neon prompt | [Original · 832 × 1248](images/t2i/4.6/styles_cinestill.png) | [Original · 848 × 1264](images/t2i/4.0/styles_cinestill.png) |
| Kodak Portra / warm film prompt | [Original · 832 × 1248](images/t2i/4.6/styles_kodak_portra.png) | [Original · 848 × 1264](images/t2i/4.0/styles_kodak_portra.png) |

### Higher-resolution rendering

An Ideogram 4.6 text-to-image example rendered at **3968 × 2640 — approximately 10.48 MP**.

![Ideogram 4.6 whale selfie rendered at approximately 10 MP](images/t2i/4.6/10mp/whale_selfie.png)

*Ideogram 4.6 — 3968 × 2640 (10.48 MP).*

[View the original full-resolution PNG](images/t2i/4.6/10mp/whale_selfie.png)

## Reference and edit examples

*Note: all of these tests were done using the python inference script, not Comfy. In some, my original "Nova" input image was prepared (upscaled, padded) before generation.*

### Basic edit: shirt change

Change the shirt to a white T-shirt with a cat graphic.

<table>
<tr>
<td width="50%" align="center" valign="top">
<a href="images/edits/references/me.png"><img src="images/edits/references/me.png" alt="Original reference" width="100%"></a><br>
<strong>Original reference</strong><br>
<a href="images/edits/references/me.png">Full resolution · 1088 × 1920</a>
</td>
<td width="50%" align="center" valign="top">
<a href="images/edits/basic-edit/shirt_change.png"><img src="images/edits/basic-edit/shirt_change.png" alt="Ideogram 4.6 — shirt edit" width="100%"></a><br>
<strong>Ideogram 4.6 — shirt edit</strong><br>
<a href="images/edits/basic-edit/shirt_change.png">Full resolution · 1088 × 1920</a>
</td>
</tr>
</table>

### Single reference: a new kitchen scene

Use a single image as the identity reference for a candid kitchen photograph, wearing a yellow sundress and cooking eggs at a stove.

<table>
<tr>
<td width="50%" align="center" valign="top">
<a href="images/edits/references/nova_prepared.png"><img src="images/edits/references/nova_prepared.png" alt="Prepared identity reference" width="100%"></a><br>
<strong>Prepared identity reference</strong><br>
<a href="images/edits/references/nova_prepared.png">Full resolution · 1184 × 1600</a>
</td>
<td width="50%" align="center" valign="top">
<a href="images/edits/kitchen/kitchen_nova_1448_seed1.png"><img src="images/edits/kitchen/kitchen_nova_1448_seed1.png" alt="Ideogram 4.6 — kitchen result" width="100%"></a><br>
<strong>Ideogram 4.6 — kitchen result</strong><br>
<a href="images/edits/kitchen/kitchen_nova_1448_seed1.png">Full resolution · 1472 × 1952</a>
</td>
</tr>
</table>

*Kitchen result: NF4, seed 1, 1472 × 1952 (about 2.87 MP), magic prompt disabled.*

[Original Nova image · 880 × 1176](images/edits/references/nova_original.jpg)

### Multiple references: adding a second person

Use the first image as the foreground identity and a second reference for the man leaning against a kitchen counter in the background, slightly out of focus.

![Kitchen example with a second identity reference](images/edits/kitchen/kitchen_comparison.png)

*Ideogram 4.6, NF4, seed 0, magic prompt disabled. Left: prepared Nova input (image 1). Center: prepared second identity input (image 2). Right: the two-reference kitchen result.*

| Image | Full resolution |
| --- | --- |
| Combined comparison | [Full resolution · 1172 × 726](images/edits/kitchen/kitchen_comparison.png) |
| Left: prepared Nova input (image 1) | [Full resolution · 1184 × 1600](images/edits/references/nova_prepared.png) |
| Center: prepared second identity input (image 2) | [Full resolution · 1088 × 1920](images/edits/references/me_prepared.png) |
| Right: two-reference kitchen result | [Full resolution · 1472 × 1952](images/edits/kitchen/kitchen_nova_me_seed0.png) |

### Multiple references with JSON prompting and object placement

Use three reference images for the woman, the dog, and the superhero cape. The JSON prompt describes the scene and uses object bounding boxes to place the woman on the left and the caped dog flying above and to her right, against a busy city street.

(I did a terrible job prompting the background/surroundings, so the "magazine cutout" effect is my fault, not the model's.)

![Three reference inputs and an Ideogram 4.6 result using JSON prompting and object placement](images/edits/json-object-placement/superdog_comparison.png)

*Top: Nova (image 1), dog (image 2), and superhero cape (image 3). Bottom: the Ideogram 4.6 result.*

| Image | Full resolution |
| --- | --- |
| Combined comparison | [Full resolution · 1536 × 1843](images/edits/json-object-placement/superdog_comparison.png) |
| Image 1: Nova reference | [Full resolution · 880 × 1176](images/edits/json-object-placement/nova.jpg) |
| Image 2: dog reference | [Full resolution · 960 × 1178](images/edits/json-object-placement/dog.jpg) |
| Image 3: superhero cape reference | [Full resolution · 2000 × 2000](images/edits/json-object-placement/superhero_cape.jpg) |
| Generated result | [Full resolution · 1760 × 1184](images/edits/json-object-placement/superdog.png) |
| Prompt-builder object-placement layout | [Full resolution · 1532 × 1022](images/edits/json-object-placement/prompt_builder.jpg) |

### Character swap: identity plus pose and scene

Replace the woman in image 1 with the woman in image 2, wearing a light blue sundress and flip flops, while preserving the pose and setting.

![Character swap: Nova identity, pose and scene, and Ideogram 4.6 result](images/edits/character-swap/character_swap_comparison.png)

*Left: Nova identity reference (image 2). Center: pose and scene reference (image 1). Right: Ideogram 4.6 result, NF4, seed 0, structured edit prompt, magic prompt disabled.*

The display starts with the identity reference; the model input order was **pose first, Nova second**. The pose reference was uniformly resized and padded by 2 gray pixels on each side to reach 1568 × 1888, without cropping or stretching.

| Image | Full resolution |
| --- | --- |
| Combined comparison | [Full resolution · 2016 × 1070](images/edits/character-swap/character_swap_comparison.png) |
| Identity reference: prepared Nova | [Full resolution · 1184 × 1600](images/edits/references/nova_prepared.png) |
| Pose and scene reference: prepared image | [Full resolution · 1568 × 1888](images/edits/references/pose_prepared.png) |
| Character-swap result | [Full resolution · 1568 × 1888](images/edits/character-swap/swap_structured_seed0.png) |
| Original pose photograph before preparation | [Full resolution · 1440 × 1738](images/edits/references/pose_original.jpg) |

### Single reference plus style direction: outdoor film photograph

Combining reference image and style direction

![Ideogram 4.6 outdoor photograph using an identity reference and film style direction](images/edits/outdoor-style/fp8_3mp_seed0.png)

*Ideogram 4.6, FP8, seed 0, 1472 × 1952 (about 2.87 MP), magic prompt disabled.*

[Full-resolution result · 1472 × 1952](images/edits/outdoor-style/fp8_3mp_seed0.png) · [Prepared identity reference · 1184 × 1600](images/edits/references/nova_prepared.png)

