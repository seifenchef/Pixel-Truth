# Pixel-Truth
Stop the "Homeopathic 2K; 4K; 8K" Scam.
The Problem
Modern streaming (or SAT transmission) is often a "placebo." 
While the container says 3840 x 2160 pixels e.g., the actual/real information density is frequently decimated by aggressive compression (Overcompressed). 
Consumers pay for a full bottle but receive only a diluted fraction of the visual "active ingredient."
Method: (Technical Logic)
This tool does not just count pixels; it measures effective information density using an iterative subtractive process:
Capture: Grab the current frame from source (A)
Degradation Loop: 
Create downscaled versions (Bn) in 0.5 dB steps (reducing entropy/detail) and upscale them back to original-source value, using a neutral algorithm.
Comparison: Mathematically compare and (using PSNR/SSIM).
Conclusion: If a version 
 (e.g., at a 1080p information level) is mathematically indistinguishable from the "4K" original 
 -> the tool exposes the truth: The extra pixels are empty.
Visual Interface: The VU Meter
To make the betrayal visible to everyone—from tech freaks to casual users—the results are displayed on a clean, sober VU Meter:
Scale: Logarithmic (dB) and Absolute (Effective Resolution, e.g., "1.2K" or "2.5K").
Reaction: Real-time needle movement reflecting bitrate fluctuations.
The "Lie Zone": Clearly marked areas where 4K labeling meets SD/HD reality.
Goal
A browser add-on (starting with YouTube) to provide a "Nutrition Label" for video quality.
