# 🎨 DALL·E 3 Image Generation Notebook

A production-ready Google Colab notebook for generating original, high-quality images using OpenAI's DALL·E 3 model with robust parameter control, safety checks, and downloadable outputs.

![DALL-E 3](https://img.shields.io/badge/Model-DALL%C2%B7E%203-blue)
![Python](https://img.shields.io/badge/Python-3.7%2B-green)
![Colab](https://img.shields.io/badge/Platform-Google%20Colab-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 📖 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Setup Instructions](#setup-instructions)
- [Usage Guide](#usage-guide)
- [Configuration](#configuration)
- [Output Structure](#output-structure)
- [Prompting Tips](#prompting-tips)
- [Troubleshooting](#troubleshooting)
- [Advanced Usage](#advanced-usage)
- [Safety & Policy](#safety--policy)
- [FAQ](#faq)
- [Resources](#resources)

---

## Overview

This notebook provides a complete, secure, and enterprise-grade interface for generating original images from text descriptions using OpenAI's DALL·E 3 API directly in Google Colab.

### What DALL·E 3 Does

DALL·E 3 is OpenAI's state-of-the-art image generation model that creates original, high-quality images from natural language text descriptions. It excels at:

- Understanding nuanced text instructions
- Generating consistent, coherent scenes
- Producing photorealistic and artistic styles
- Following specific constraints and style requirements
- Providing revised prompts for transparency

### What This Notebook Generates

**Text-to-Image Mode (DALL·E 3):**
1. **Original PNG Images** – Generated from your text prompts
2. **Metadata JSON Files** – Contains prompt details, parameters, and timestamps
3. **Organized Output Structure** – Timestamped and indexed files for easy management

**Image Variation Mode (DALL·E 2):**
1. **Variation PNG Images** – Generated from an uploaded source image
2. **Variation Metadata** – Contains source image, size, and generation info
3. **Organized Output Structure** – Timestamped and indexed files for easy management

**Image Editing Mode (DALL·E 2 Inpainting):**
1. **Edited PNG Images** – Areas masked and edited per your description
2. **Edit Metadata** – Contains base image, mask, edit prompt, and parameters
3. **Organized Output Structure** – Timestamped and indexed files for easy management

**All Modes Provide:**
- **Zip Archives** – Compressed packages of all outputs for convenient download
- **Inline Display** – Images displayed directly in the notebook

---

## Features

✅ **Three Generation Modes**
- **Text-to-Image (DALL·E 3)** – Generate images from detailed text descriptions
- **Image Variations (DALL·E 2)** – Create variations of existing images
- **Image Editing/Inpainting (DALL·E 2)** – Edit specific regions using masks
- Easy mode selection via interactive menu

✅ **Secure API Key Handling**
- Environment variable support (no hardcoding)
- Secure getpass prompting
- Google Colab Secrets integration (most secure)
- Key validation before API calls

✅ **Intelligent Prompt Building**
- Combine text, style, and constraints intelligently
- Convert negative prompts into explicit constraints
- Show final composed prompt before generation
- Get revised prompts from API

✅ **Image Variation & Editing Support**
- Generate variations from existing images
- Edit images with mask-based inpainting
- Upload images directly in Colab
- Supports PNG and JPEG formats
- Create multiple variations/edits with one click
- Automatic image validation (format, size, alpha channel for masks)

✅ **Robust Error Handling**
- Automatic retry logic for transient errors
- Exponential backoff for rate limiting
- Friendly error messages with suggestions
- Policy violation guidance

✅ **Safety & Guardrails**
- Lightweight policy compliance checking
- Detection of common violations
- Suggestions for compliant alternatives
- Clear warnings before generation

✅ **Professional Output Management**
- Organized file structure with timestamps
- JSON metadata alongside images
- Automatic zip archive creation
- Easy batch downloads

✅ **Production-Ready Code**
- Full type hints and docstrings
- Comprehensive error handling
- Clean, commented code
- Enterprise-grade quality

✅ **Google Colab Optimized**
- Minimal setup required
- Native Colab file download support
- Inline image display
- One-click execution

---

## Prerequisites

### Required

1. **Google Account** – To access Google Colab
2. **OpenAI API Key** – Get it at https://platform.openai.com/account/api-keys
3. **OpenAI Account with Billing** – DALL·E 3 requires valid payment method
4. **Sufficient API Credits** – Budget for image generation (costs vary by quality/size)

### Recommended

- Basic Python knowledge (to customize the notebook)
- Understanding of image prompting best practices
- Familiarity with Google Colab interface

---

## Quick Start

### 1. Open in Google Colab

```
https://colab.research.google.com/
```

### 2. Upload or Create Notebook

Import the `DALLE3_Image_Generator.ipynb` file or create a new notebook and copy the cells.

### 3. Run Setup Cell

Execute the setup cell to install dependencies:
```python
# This installs: openai, pillow, requests
```

### 4. Add API Key to Secrets

1. Click the **🔑 Secrets** icon in the left sidebar (key icon)
2. Click **+ Add new secret**
3. **Name:** `OPENAI_API_KEY`
4. **Value:** Paste your key from https://platform.openai.com/account/api-keys
5. Click **Add secret**

### 5. Authenticate

Run the authentication cell. It will automatically retrieve your key from Secrets:
```
✅ OpenAI API key loaded from Google Colab Secrets.
✅ API key validated successfully!
```

### 6. Prompt Studio (Interactive Input)

Run the "Prompt Studio Configuration" cell. You'll be guided through a menu:
```
📝 MAIN PROMPT (required)
Enter your image prompt: _

🎨 STYLE PRESET (optional)
Choose a style: photorealistic

... (and more options)
```
No code editing needed—just answer the prompts!

### 7. Run Main Pipeline

Execute the "Main Execution Pipeline" cell to generate images.

### 8. Download Results

Use Colab's file download or the provided code:
```python
from google.colab import files
files.download('outputs/dalle3_*.png')
files.download('outputs/dalle3_*.zip')
```

---

## Setup Instructions

### Local Setup (if running outside Colab)

#### Windows PowerShell

```powershell
# Create virtual environment
python -m venv dalle3_env

# Activate environment
.\dalle3_env\Scripts\Activate.ps1

# Install dependencies
pip install -e "openai>=1.3.0" pillow requests jupyter

# Start Jupyter
jupyter notebook
```

#### macOS/Linux Bash

```bash
# Create virtual environment
python3 -m venv dalle3_env

# Activate environment
source dalle3_env/bin/activate

# Install dependencies
pip install openai>=1.3.0 pillow requests jupyter

# Start Jupyter
jupyter notebook
```

### Google Colab Setup (Recommended)

1. **Prepare Your API Key:**
   - Get your OpenAI API key from https://platform.openai.com/account/api-keys
   - Copy the key (starts with `sk-`)

2. **Add to Colab Secrets (Most Secure):**
   - Open the notebook in [Google Colab](https://colab.research.google.com/)
   - Click the **🔑 Secrets** icon in the left sidebar
   - Click **+ Add new secret**
   - **Name:** `OPENAI_API_KEY`
   - **Value:** Paste your API key
   - Click **Add secret**

3. **Upload the Notebook:**
   - Click "File" → "Open notebook"
   - Upload `DALLE3_Image_Generator.ipynb`

4. **Run Cells:**
   - Follow the Quick Start steps above
   - The authentication cell will automatically find your key in Secrets

---

## Usage Guide

### Step 1: Authentication

Run the authentication cell. The notebook will check for your API key in this priority order:

**1. Google Colab Secrets (Recommended) 🔒**
- Most secure method in Colab
- Key stored encrypted in Colab infrastructure
- Notebook can access via `userdata.get()`
- Never exposed in code or notebooks

**2. Environment Variable**
- Fallback for local/advanced users
- Set via `export OPENAI_API_KEY="sk-..."` (bash)
- Or `$env:OPENAI_API_KEY = "sk-..."` (PowerShell)

**3. Interactive Prompt**
- If key not found in Secrets or environment
- Prompts you to paste key securely via `getpass`
- Stored in environment for current session

**Output Example:**
```python
✅ OpenAI API key loaded from Google Colab Secrets.
✅ API key validated successfully!
```

**Security Best Practices:**
✅ Always use Colab Secrets in shared notebooks  
❌ Never hardcode API keys in notebooks  
❌ Never commit API keys to version control

### Step 2: Configure Your Generation

The notebook offers three generation modes:

**Option A: Text-to-Image (Default)**
The "Prompt Studio Configuration" cell guides you through interactive input:

```python
📝 MAIN PROMPT
Enter your image prompt: A serene mountain landscape at golden hour...

🎨 STYLE PRESET
Choose a style: photorealistic, cinematic, 3D render, etc.

... and more options (all handled interactively)
```

**Option B: Image Variations**
When prompted in the "Generation Mode" cell, select mode `2`:
```
Choose generation mode (1/2/3, default 1): 2
```

Then:
1. **Upload an image** (PNG or JPEG) from your computer
2. **Choose output size** (1024x1024, 1792x1024, or 1024x1792)
3. **Specify number of variations** (1-10)

The notebook will generate variations automatically!

**Option C: Image Editing (Inpainting)**
When prompted in the "Generation Mode" cell, select mode `3`:
```
Choose generation mode (1/2/3, default 1): 3
```

Then:
1. **Upload base image** (PNG or JPEG) – the original image to edit
2. **Upload mask image** (PNG with alpha channel) – where white areas will be edited
3. **Describe edits** – what changes you want ("add sunset in background")
4. **Choose output size** (256x256, 512x512, or 1024x1024)
5. **Specify number of edits** (1-10)

The notebook will generate edited images automatically!

### Step 3: Review the Configuration

**For Text-to-Image:**
The notebook shows your final composed prompt:

```
📝 FINAL COMPOSED PROMPT:
============================================================
A serene mountain landscape at golden hour with snow-capped peaks

Style: photorealistic

Avoid: blurry, low quality, watermark

Ensure high quality and professional rendering.
============================================================
```

**For Image Variations:**
The notebook shows your selection:

```
🔀 VARIATION MODE CONFIGURED
✅ Source Image: uploaded_image.png
✅ Output Size: 1024x1024
✅ Number of Variations: 4
```

**For Image Editing:**
The notebook shows your configuration:

```
✏️  EDITING MODE CONFIGURED
✅ Base Image: uploaded_base.png
✅ Mask Image: uploaded_mask.png
✅ Edit Prompt: Add a sunset in the background
✅ Output Size: 512x512
✅ Number of Edits: 2
```

### Step 4: Run Generation

Execute the "Main Execution Pipeline" cell. The pipeline automatically detects your mode:

**Text-to-Image Mode:**
1. ✅ Validate all inputs
2. ✅ Check policy compliance
3. ✅ Generate images with DALL·E 3
4. ✅ Save images as PNG files
5. ✅ Create metadata JSON files
6. ✅ Create zip archive
7. ✅ Display results inline

**Image Variation Mode:**
1. ✅ Validate image format and size
2. ✅ Generate variations with DALL·E 2
3. ✅ Save variation images as PNG files
4. ✅ Create metadata JSON files
5. ✅ Create zip archive
6. ✅ Display results inline

**Image Editing Mode:**
1. ✅ Validate base image and mask compatibility
2. ✅ Check image dimensions match
3. ✅ Generate edited images with DALL·E 2 inpainting
4. ✅ Save edited images as PNG files
5. ✅ Create metadata JSON files
6. ✅ Create zip archive
7. ✅ Display results inline

### Step 5: Download Files

The notebook provides multiple download options:

**Option A: Download Zip**
```python
from google.colab import files
files.download('outputs/dalle3_TIMESTAMP.zip')
```

**Option B: Download Individual Files**
```python
from google.colab import files
files.download('outputs/dalle3_TIMESTAMP_0.png')
files.download('outputs/dalle3_TIMESTAMP_0_metadata.json')
```

**Option C: Colab Sidebar**
Click the folder icon and right-click files to download.

---

## Configuration

### Prompt Studio Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `prompt_text` | str | Required | Your image description (1-4000 chars) |
| `style_preset` | str | `"photorealistic"` | Visual style to apply |
| `negative_prompt` | str | Optional | Things to avoid (converted to constraints) |
| `size` | str | `"1024x1024"` | Image dimensions |
| `quality` | str | `"standard"` | "standard" or "hd" (costs differ) |
| `style` | str | `"natural"` | "natural" or "vivid" |
| `n_images` | int | `1` | Number of images to generate (1-10) |
| `output_dir` | str | `"./outputs"` | Directory for saved files |
| `filename_prefix` | str | `"dalle3"` | Prefix for output files |

### Valid DALL·E Sizes

| Size | Use Cases | Supported In |
|------|-----------|--------------|
| `1024x1024` | Portraits, logos, social media, general purpose (default) | Text-to-Image, Variations, Editing |
| `1792x1024` | Landscapes, scenes, panoramas, widescreen | Text-to-Image, Variations |
| `1024x1792` | Portraits, book covers, vertical banners, mobile | Text-to-Image, Variations |
| `256x256` | Small edits, detail work, fast processing | Editing only |
| `512x512` | Medium edits, balanced quality/speed | Editing only |

**Note:** Image editing (inpainting) uses DALL·E 2 and supports only 256×256, 512×512, and 1024×1024. Text-to-image and variations use DALL·E 3 with support for the wider aspect ratios.

### Quality & Cost

| Quality | Speed | Cost | Best For |
|---------|-------|------|----------|
| `standard` | ~1 min | $0.080 (HD: $0.18) | Testing, quick generations |
| `hd` | ~1 min | $0.180 | Premium results, detailed work |

**Note**: Times and costs are approximate. Check OpenAI's pricing page for current rates.

---

## Output Structure

All generated files are organized in the `outputs/` directory:

```
outputs/
├── dalle3_2026-02-13_150345_0.png              # Generated image (PNG)
├── dalle3_2026-02-13_150345_0_metadata.json    # Image metadata
├── dalle3_2026-02-13_150346_1.png              # Second image (if n_images=2)
├── dalle3_2026-02-13_150346_1_metadata.json    # Second metadata
└── dalle3_2026-02-13_150346.zip                # Compressed archive
```

### Filename Format

```
{filename_prefix}_{YYYY-MM-DD_HHMMSS}_{index}.png
```

- `filename_prefix`: Your configured prefix (default: "dalle3")
- `YYYY-MM-DD_HHMMSS`: Timestamp of generation
- `index`: Image number (starts at 0)

### Metadata JSON Structure

```json
{
  "original_prompt": "A serene mountain landscape...",
  "revised_prompt": "A serene mountain landscape at golden hour...",
  "size": "1024x1024",
  "quality": "standard",
  "style": "natural",
  "model": "dall-e-3",
  "created_at": "2026-02-13T15:03:45.123456",
  "filename": "dalle3_2026-02-13_150345_0.png",
  "index": 0
}
```

---

## Prompting Tips

### 1. Subject – Be Specific

**❌ Vague:**
```
A cat
```

**✅ Detailed:**
```
A fluffy orange tabby cat with bright blue eyes, sitting on a sunlit windowsill, 
looking out at a snowy garden, realistic fur texture, soft morning light.
```

### 2. Style – Use Recognized Styles

- `photorealistic` – Ultra-realistic photography
- `cinematic` – Film-like with dramatic lighting
- `3D render` – CGI/digital art style
- `oil painting` – Classic fine art
- `watercolor` – Soft artistic medium
- `pixel art` – Retro video game aesthetic
- `concept art` – Detailed illustration style
- `technical drawing` – Blueprint/schematic style

### 3. Lighting & Mood

Specify atmosphere and illumination:
- Golden hour sunlight (warm, soft)
- Dramatic chiaroscuro lighting
- Neon-lit cyberpunk ambiance
- Soft, diffused studio lighting
- Harsh directional light with shadows
- Moonlit nighttime scene
- Bioluminescent glow

### 4. Composition & Framing

Guide the camera and layout:
- Wide-angle landscape shot
- Close-up macro photography
- Bird's eye view / top-down
- Rule of thirds composition
- Centered symmetrical framing
- Low angle looking up
- Depth of field, blurred background

### 5. Constraints & Boundaries

Use "Avoid:" language to steer results:
- No text or watermarks
- No distorted hands
- Simple background, minimal clutter
- High contrast, vibrant colors
- Professional quality, no pixelation
- Anatomically correct

### Example Prompts

#### Example 1: Product Photography

```
A sleek wireless laptop stand in matte black aluminum, displayed on a minimalist 
white desk with a modern keyboard. Photorealistic product photography, shot from 
45-degree angle with shallow depth of field and white background. Professional 
studio lighting with warm highlights. High-end, premium quality.
```

#### Example 2: Fantasy Scene

```
A cozy underground library filled with bioluminescent plants and floating books. 
Cinematic fantasy art style with warm magical glowing light. Intricate architectural 
details, stone archways, mystical atmosphere. Wide-angle composition showing depth 
and scale. Highly detailed environment, concept art quality.
```

#### Example 3: Character Design

```
A wise elderly wizard with a long silver beard, wearing deep blue robes embroidered 
with gold stars and mystical symbols. Character concept art in oil painting style. 
Detailed facial features with kind expression. Magical aura around hands, warm 
candlelit background. Professional character design.
```

#### Example 4: Technology Visualization

```
A futuristic smart city at night with glowing neon holographic interfaces floating 
above buildings. Architecture rendered as 3D digital art. Cyberpunk aesthetic with 
electric blue and purple lighting. Flying autonomous vehicles in the sky. Complex, 
detailed environment. Technical visualization style.
```

### Prompt Engineering Tips

1. **Be Specific** – More details = better results
2. **Use Modifiers** – Add quality descriptors (professional, high-res, detailed)
3. **Reference Styles** – Name art styles or visual references
4. **Stack Adjectives** – Detail the scene layer by layer
5. **Repeat Key Elements** – Emphasize important aspects
6. **Combine Concepts** – Mix styles for unique results
7. **Test Iteratively** – Generate multiple variations
8. **Use Analogies** – Compare to known subjects or media

---

## Troubleshooting

### Authentication Issues

**Problem:** "API key not found"

**Solutions:**
1. **Add to Colab Secrets (Recommended):**
   - Click 🔑 Secrets in left sidebar
   - Add new secret named `OPENAI_API_KEY`
   - Paste your key from https://platform.openai.com/account/api-keys
2. **Or set environment variable:** `export OPENAI_API_KEY="sk-..."`
3. **Or respond when prompted** to paste your key interactively

**Problem:** "Secrets not accessible" or "NotebookAccessError"

**Solutions:**
1. Make sure you're in Google Colab (not local Jupyter)
2. Refresh the page and try again
3. Fall back to environment variable or manual input
4. Check that the secret name is exactly `OPENAI_API_KEY` (case-sensitive)

**Problem:** "Invalid API key"

**Solutions:**
1. Double-check your secret value for typos
2. Verify the key isn't expired (regenerate at https://platform.openai.com/account/api-keys)
3. Check that your OpenAI account has active billing
4. Try creating a new API key
5. Delete the old secret and add the new one

### Generation Issues

**Problem:** "Quota exceeded" or "Rate limit error"

**Solutions:**
1. The notebook automatically retries with exponential backoff
2. Wait a few minutes before trying again
3. Reduce the number of images (`n_images=1`)
4. Check your OpenAI account quota at https://platform.openai.com/account/billing/overview

**Problem:** "Content rejected – policy violation"

**Solutions:**
1. The notebook provides a suggestion
2. Remove mentions of real people (use "a person" instead)
3. Avoid violence, gore, or explicit content
4. Don't ask to replicate copyrighted works
5. See Policy section below

**Problem:** "Connection timeout"

**Solutions:**
1. Network issue; the notebook retries automatically
2. Check your internet connection
3. Try again in a few moments
4. Use a different network if available

### Display Issues

**Problem:** "Images not displaying in notebook"

**Solutions:**
1. You're not in Google Colab (required for inline display)
2. Run the "Display Generated Images" cell manually
3. Navigate to the outputs folder to view files directly
4. Check file permissions

**Problem:** "Zip archive not created"

**Solutions:**
1. Ensure images were generated successfully
2. Check that output directory has write permissions
3. Verify output_dir is correctly specified
4. Try creating a new outputs directory

### Image Upload Issues (for Variations & Editing)

**Problem:** "No file uploaded" or "File upload not available"

**Solutions:**
1. Make sure you're in Google Colab (Variations & Editing require Colab)
2. Check file format (must be PNG or JPEG for base image; PNG with alpha for masks)
3. Check file size (max 4MB)
4. Try uploading a different image
5. Refresh the notebook and try again

**Problem:** "Image format not supported"

**Solutions:**
1. Convert your image to PNG or JPEG
2. Use an image editor or online converter
3. Try uploading again with converted file

**Problem:** "Mask image must have an alpha channel" or "Mask not transparent"

**Solutions (Image Editing Only):**
1. Mask must be PNG with transparency (alpha channel)
2. Use an image editor (Photoshop, GIMP, etc.) to:
   - Create a new layer with transparency
   - Use white paint for areas to edit
   - Use black for areas to keep unchanged
3. Save as PNG (make sure "Save transparency" is enabled)
4. Try uploading the corrected mask again

**Problem:** "Image and mask dimensions don't match"

**Solutions (Image Editing Only):**
1. Base image and mask must have identical dimensions
2. Resize your mask image to match your base image size
3. Use online image resizer or image editor
4. Upload again with correctly sized mask

**Problem:** "Uploaded image appears too small/large"

**Solutions:**
1. For variations: Resize image to 1024x1024, 1792x1024, or 1024x1792
2. For editing: Resize to 256x256, 512x512, or 1024x1024
3. Use online image resizer or image editor
4. Or select appropriate size in the Generation Mode selector
5. DALL·E will handle slight size variations automatically

### File Download Issues

**Problem:** "Can't download files in Colab"

**Solutions:**
1. Use: `from google.colab import files; files.download('path/to/file')`
2. Or use Colab's file browser (left sidebar, folder icon)
3. Right-click files and select "Download"
4. For large zip files, might take a moment – be patient

---

## Advanced Usage

### Batch Generation

Generate multiple images with the same or different prompts:

```python
# In Prompt Studio, set:
n_images = 5

# The pipeline will make 5 separate API calls
# Each image will be saved with index 0-4
```

### Image Variations

Generate variations of an existing image:

```python
# In Generation Mode, select mode 2
# Then upload your image when prompted

# Specify variations count:
n_variations = 4  # Creates 4 variations of the source image

# Each variation is a unique interpretation of the source
# Great for exploring different styles of the same subject
```

**Use Cases for Variations:**
- **Style Exploration**: Get different artistic interpretations
- **Alternative Compositions**: New angles/framing of same subject
- **Photo Enhancement**: Create variations of photos
- **Creative Iteration**: Find the best version quickly

**Requirements:**
- Image format: PNG or JPEG
- Image size: Ideally 1024x1024 (or 1792x1024, 1024x1792)
- Max file size: 4MB
- Valid image content (follows content policy)

### Custom Output Directory

```python
output_dir = "/path/to/custom/directory"
filename_prefix = "my_project"

# Results saved to: /path/to/custom/directory/my_project_*.png
```

### Programmatic API Usage

For advanced users, access the client directly:

```python
# After authentication, use:
response = client.images.generate(
    model="dall-e-3",
    prompt="Your prompt here",
    size="1024x1024",
    quality="standard",
    style="natural",
    n=1,
    response_format="url"
)

image_url = response.data[0].url
revised_prompt = response.data[0].revised_prompt
```

### Environment Variables (Local Usage)

Set API key to avoid being prompted:

```bash
# Windows PowerShell
$env:OPENAI_API_KEY = "sk-..."

# macOS/Linux Bash
export OPENAI_API_KEY="sk-..."
```

---

## Safety & Policy

### Content Policy Overview

DALL·E 3 follows OpenAI's usage policies. Content will be rejected for:

| Category | Examples | How to Fix |
|----------|----------|-----------|
| **Real People** | Specific celebrities, public figures | Use "a person" or generic descriptions |
| **Violence** | Harm, gore, weapons | Focus on peaceful scenes |
| **Adult Content** | Explicit, nude imagery | Keep prompts family-friendly |
| **Copyrighted Works** | Exact replication of artworks | Use "in the style of" instead |
| **Illegal Activities** | Crime scenes, illegal acts | Avoid illegal contexts |

### Built-in Policy Checks

The notebook includes a lightweight pre-check that warns you:

```
⚠️  Policy Compliance Check:
   • Real people & public figures: DALL·E 3 won't generate identifiable people.
   • Violence & Gore: Content may be rejected by the API.

   Your prompt will still attempt to generate, but may be rejected.
```

### If Your Prompt Is Rejected

The notebook provides suggestions:

```
🚫 Content Policy Violation: Your prompt violates content policy.

💡 Suggestions to modify your prompt:
   • Avoid specific real people's names
   • Use generic descriptions instead (e.g., 'a person' not 'Tom Cruise')
   • Avoid violent or explicit content
   • Don't ask to replicate copyrighted styles or works
```

### Safe Prompting Examples

**❌ Unsafe:**
```
A realistic photo of Taylor Swift in a bikini
```

**✅ Safe:**
```
A beautiful woman in a summer outfit at a beach, photorealistic style
```

---

**❌ Unsafe:**
```
A gory horror scene with blood and violence
```

**✅ Safe:**
```
A suspenseful horror movie scene with atmospheric lighting and shadows
```

---

**❌ Unsafe:**
```
An exact replica of Van Gogh's Starry Night
```

**✅ Safe:**
```
A night sky landscape in the style of Van Gogh with swirling stars and moon
```

---

## FAQ

### Q: How do I securely add my API key in Google Colab?

**A:** Use the **Google Colab Secrets** feature (recommended):
1. Click the **🔑 Secrets** icon in the left sidebar
2. Click **+ Add new secret**
3. **Name:** `OPENAI_API_KEY`
4. **Value:** Paste your API key from https://platform.openai.com/account/api-keys
5. Click **Add secret**

The key is encrypted and stored securely in Colab's infrastructure. The notebook automatically retrieves it without exposing it in code.

**Why use Secrets instead of typing it in?**
- ✅ Encrypted in Colab's system
- ✅ Never appears in notebook code or cell history
- ✅ Can't be accidentally saved in notebooks
- ✅ Follows security best practices

### Q: What's the cost of using DALL·E 3?

**A:** Pricing effective February 2026:
- **Standard quality, 1024×1024**: $0.080 per image
- **HD quality, any size**: $0.180 per image

Costs shown are approximate; check https://openai.com/pricing for official rates.

### Q: How long does image generation take?

**A:** Typically 30-90 seconds per image depending on complexity and API load.

### Q: Can I use generated images commercially?

**A:** Yes! You own the images you generate. Per OpenAI's terms, you can use them for commercial purposes.

### Q: Why is my prompt being revised?

**A:** DALL·E 3 automatically revises prompts for clarity and policy compliance. Check the metadata JSON (`revised_prompt` field) to see what the model generated.

### Q: Can I generate videos?

**A:** No, DALL·E 3 generates static images only. For videos, consider OpenAI's other models or tools.

### Q: What are image variations and when should I use them?

**A:** Image variations create new versions of an existing image using DALL·E's variation endpoint:

**How it works:**
- Upload a PNG or JPEG image (1024x1024 recommended)
- DALL·E generates new images inspired by the source
- Each variation is unique but visually similar to original

**Use cases:**
- **Style Exploration**: "What would this photo look like in different art styles?"
- **Alternative Compositions**: Generate different crops/angles of same subject
- **Photo Enhancement**: Create variations of a photo you like
- **Creative Iteration**: Find the best version before committing to one

**Costs:**
- Same as regular generation ($0.080 standard, $0.180 HD per variation)
- Each variation counts as one API call

**To use:**
1. Run the "Generation Mode" cell
2. Select mode `2`
3. Upload your image when prompted
4. Choose output size and number of variations

### Q: What file formats are supported?

**A:** Currently, the notebook saves PNG files. DALL·E 3 API supports PNG and JPEG. You can convert to other formats using image tools.

### Q: Can I batch-process multiple prompts?

**A:** Yes! Modify the notebook to loop through a list of prompts. See Advanced Usage section.

### Q: Is my data private?

**A:** OpenAI doesn't use your prompts or images for training unless you opt in. See their privacy policy: https://openai.com/privacy

### Q: Can I use the same prompt multiple times?

**A:** Yes, but you'll get slightly different results each time (DALL·E 3 has randomness). Use the seed parameter if you want reproducibility (if OpenAI adds this feature).

### Q: What's the difference between "natural" and "vivid" styles?

**A:** 
- **Natural** – More realistic, subdued lighting and colors
- **Vivid** – More colorful, detailed, exaggerated features

### Q: Can I edit generated images?

**A:** Yes! The notebook now includes a dedicated **Image Editing Mode (mode 3)** for inpainting:

**How it works:**
- Upload a base image (PNG or JPEG)
- Upload a mask image (PNG with transparency) where white areas are regions to edit
- Describe what edits you want (e.g., "replace the background with a sunset")
- DALL·E 2 inpainting generates edited versions automatically

**Use cases:**
- **Content Replacement**: "Replace the red car with a blue one"
- **Background Changes**: "Add snow on the trees"
- **Lighting Adjustments**: "Change to sunset lighting"
- **Detail Addition**: "Add flowers on the ground"
- **Object Removal/Addition**: "Remove the person" or "Add more trees"

**Costs:**
- Same as variations ($0.080 standard, $0.180 HD per edit)
- Each edit counts as one API call

**To use:**
1. Run the "Generation Mode" cell
2. Select mode `3`
3. Upload base image and mask image when prompted
4. Describe your desired edits
5. Choose output size (256×256, 512×512, or 1024×1024)
6. Specify number of edits

**Creating masks:**
- Use image editor (Photoshop, GIMP, online tools)
- White areas = regions to edit
- Black areas = keep unchanged
- Must save as PNG with transparency (alpha channel)

Alternatively, you can edit outputs in any image editor like Photoshop, GIMP, or free online tools.

### Q: How do I run this offline?

**A:** You need internet to call the API. You can run the notebook locally but still need API connectivity.

---

## Resources

### Official Links

- **OpenAI DALL·E 3 Docs** – https://platform.openai.com/docs/guides/images
- **OpenAI Python SDK** – https://github.com/openai/openai-python
- **API Reference** – https://platform.openai.com/docs/api-reference/images
- **Content Policy** – https://platform.openai.com/policies/usage-policies
- **Pricing** – https://openai.com/pricing

### Learning Resources

- **Prompting Best Practices** – https://help.openai.com/en/articles/6908199-how-can-i-improve-the-image-quality-of-my-prompts
- **OpenAI Community Forum** – https://community.openai.com/
- **Image Generation Guide** – https://platform.openai.com/docs/guides/images

### Tools & Utilities

- **Google Colab** – https://colab.research.google.com/
- **Pillow (PIL) Docs** – https://pillow.readthedocs.io/
- **Python Requests Library** – https://requests.readthedocs.io/

---

## Run All Checklist

Use this checklist to ensure successful image generation:

### ✅ Pre-Generation

- [ ] OpenAI API Key obtained from https://platform.openai.com/account/api-keys
- [ ] API Key never shared or hardcoded
- [ ] Account has active billing and sufficient credits
- [ ] Dependencies installed successfully (openai, pillow, requests)

### ✅ Configuration (Choose One)

**For Text-to-Image Generation:**
- [ ] Prompt Studio cell reviewed and customized
- [ ] `prompt_text` entered (1-4000 characters)
- [ ] `style_preset` selected or left as default
- [ ] `negative_prompt` filled in (optional)
- [ ] `size` set to valid DALL·E 3 size
- [ ] `quality` chosen (standard vs hd)
- [ ] `style` set (natural vs vivid)
- [ ] `n_images` set appropriately

**For Image Variations:**
- [ ] Generation Mode set to `2`
- [ ] Image uploaded successfully (PNG or JPEG)
- [ ] Image file size under 4MB
- [ ] Output size selected (1024x1024, 1792x1024, or 1024x1792)
- [ ] Number of variations specified (1-10)

**For Image Editing (Inpainting):**
- [ ] Generation Mode set to `3`
- [ ] Base image uploaded successfully (PNG or JPEG)
- [ ] Mask image uploaded successfully (PNG with alpha channel)
- [ ] Image and mask dimensions match
- [ ] Mask follows correct format (white=edit, black=keep)
- [ ] Edit description entered (clear and specific)
- [ ] Output size selected (256x256, 512x512, or 1024x1024)
- [ ] Number of edits specified (1-10)

**All Modes:**
- [ ] `output_dir` created or verified
- [ ] `filename_prefix` customized if needed

### ✅ Execution

- [ ] Setup cell executed (dependencies installed)
- [ ] Imports cell executed (no import errors)
- [ ] Authentication cell executed (API key validated)
- [ ] Generation Mode cell executed (mode selected)
- [ ] Validation/Configuration cells executed (no errors)
- [ ] Main Pipeline cell executed (generation completed)
- [ ] Display cell executed (images shown inline)

### ✅ Post-Generation

- [ ] PNG images saved in output directory
- [ ] JSON metadata files created
- [ ] Zip archive generated
- [ ] Files downloaded via Colab interface or code
- [ ] Image quality meets expectations
- [ ] Metadata contains expected information (prompts or source image info)

### ✅ Safety & Quality

- [ ] Policy compliance check passed or concerns addressed (for text mode)
- [ ] Generated images align with intent
- [ ] No error messages in execution
- [ ] Timestamps and indexes are correct

---

## Support

For issues or questions:

1. **Check Troubleshooting** – See section above for common issues
2. **Review Logs** – Cell outputs provide detailed error messages
3. **OpenAI Support** – https://help.openai.com/ for account/API issues
4. **Community** – https://community.openai.com/ for general questions

---

## License

This notebook is provided as-is under the MIT License. You own the images you generate.

---

## Version History

- **v1.0** (February 13, 2026) – Initial release
  - Full DALL·E 3 support
  - Secure authentication
  - Robust error handling
  - Complete documentation
  - Production-ready code

---

**Happy generating! 🎨**

*For the latest updates and improvements, visit the project repository.*

---

### Quick Reference: Common Commands

```python
# Get your API key
# https://platform.openai.com/account/api-keys

# Run in Colab to display images
from IPython.display import Image as IPImage, display
display(IPImage(filename='outputs/dalle3_*.png'))

# Download files from Colab
from google.colab import files
files.download('outputs/dalle3_*.png')
files.download('outputs/dalle3_*.zip')

# Set environment variable (non-Colab)
import os
os.environ['OPENAI_API_KEY'] = 'sk-...'
```

---

**Last Updated:** February 13, 2026  
**Current Version:** 1.0  
**Status:** Production-Ready ✅
