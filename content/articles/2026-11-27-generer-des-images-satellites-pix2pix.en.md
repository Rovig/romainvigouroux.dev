---
title: "Generating a satellite image from a building map with Pix2Pix"
description: "A conditional GAN (U-Net + PatchGAN) trained on the Inria Aerial Image Labeling dataset turns a building mask into a satellite image, with four environment styles."
date: 2026-11-27
lastmod: 2026-11-28
slug: generating-satellite-images-pix2pix
tags: [Computer vision, AI architecture]
keywords: [Pix2Pix, conditional GAN, U-Net, PatchGAN, satellite image, Inria Aerial Image Labeling, PSNR]
tldr: "Pix2Pix learns the mapping between a building mask and the real satellite image. Most of the work isn't the network, which is well known, but everything around it: tile slicing, early stopping on PSNR, resumable training, detecting the architecture from the checkpoint."
problem: "Producing a plausible satellite image from a simple binary map showing where the buildings are."
context: "Project for the RCP211 module, in Python, trained on the public Inria Aerial Image Labeling dataset."
constraints:
  - "Images and masks paired tile by tile"
  - "Long training that must be interruptible and resumable"
  - "Run on an NVIDIA GPU, an Apple Silicon Mac or a CPU"
  - "Generate from a hand-drawn map, not only from the dataset"
stack: [Python, PyTorch, Pix2Pix, U-Net, PatchGAN, Weights & Biases]
outcome: "A complete training and generation pipeline, with four environment styles (urban, maritime, nature, default), optional upscaling and unit tests. [TO CONFIRM: PSNR achieved, number of epochs, sample images]"
faq:
  - q: "What is Pix2Pix?"
    a: "Pix2Pix is a conditional generative adversarial network: a generator learns to turn an input image into an output image, while a discriminator learns to tell real pairs from generated ones. It is used for image-to-image translation, for example from a map to a photo."
  - q: "Why a PatchGAN discriminator?"
    a: "Instead of judging the whole image, the PatchGAN discriminator judges each small patch. That pushes the generator towards realistic local textures, which matter a lot for roofs, roads or vegetation seen from above."
  - q: "When should you stop training a GAN?"
    a: "GAN losses oscillate and don't clearly tell you when the model is good. This project measures PSNR on a validation set every five epochs and stops training after twenty validations without improvement, keeping the best model."
---
For the RCP211 module, I trained a Pix2Pix-style conditional GAN that turns a binary building map into a satellite
image. The network is classic: a U-Net generator against a PatchGAN discriminator. The real work went into everything
around it: tile preparation, the stopping criterion, resumable training and generation from a hand-drawn map.

## From black and white to the view from above

At the start, a very simple mask: white where there's a building, black everywhere else. At the end, you need an
image that looks like a real satellite view, with believable roofs, roads and vegetation.

The Inria Aerial Image Labeling dataset provides exactly those pairs: aerial tiles and their building masks.

## A GAN doesn't know when to stop

**You need an outside judge.** The generator and discriminator losses oscillate against each other. To know whether
the images are really improving, you need an independent measure.

**The tiles are too big for the network.** They have to be sliced and resized without the image and its mask drifting
by a single pixel.

**Training is long.** Two hundred epochs by default, checkpoints of several hundred megabytes: you must be able to stop
and resume without losing anything.

**A hand-drawn map isn't a dataset tile.** It has neither the size nor the proportions of the training data.

## The good ideas that weren't

| Option | Why I ruled it out |
|---|---|
| An unconditional GAN | Generates arbitrary satellite images that ignore the given map |
| Stopping on the generator loss | Unreliable for a GAN: the loss doesn't reflect perceived quality |
| A single fixed image size | Too rigid; the project handles 256 and 512 pixels |

## The pipeline, from mask to image

```text
Inria tile (image + mask) ─► 4 patches ─► resize (256 or 512)
                                              │
              U-Net generator ◄───────────────┤ mask
                    │ generated image         │
                    ▼                         ▼
          PatchGAN discriminator  ◄──  real satellite image
                    │
     adversarial loss + 100 × L1 loss ─► PSNR validation every 5 epochs
                                        └─► best model, stop after 20 validations without progress
```

**The data**: 20% of the tiles are held out for validation, and each tile yields four patches.

**Training** combines the adversarial loss with an L1 loss weighted by 100, so the generated image stays faithful to
the map. PSNR (peak signal-to-noise ratio) measured on validation picks the best model and triggers early stopping.

**Resuming** works from any periodic checkpoint, and compute picks CUDA, an Apple Silicon Mac's GPU (MPS) or the CPU on
its own.

**Generation** detects the architecture (256 or 512) from the checkpoint, resizes the input map accordingly and offers
four moods: urban, maritime, nature and default, with optional upscaling.

## What it delivered

A complete pipeline: resumable training, samples generated at every step, loss charts, optional Weights & Biases
tracking, generation from any map, and unit tests.

[TO CONFIRM: validation PSNR achieved, number of epochs actually trained, sample images to publish.]
