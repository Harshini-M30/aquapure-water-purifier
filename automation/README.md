# AquaPure – Daily AI Instagram Automation (Part 2)

Posts **one product to Instagram every day at 12:00 PM IST**, with an **AI-generated image** and an **AI-generated caption and hashtags**. Nobody has to do anything once it is running.

Instagram account: **@aquapure_elixiar** · Product source: Google Sheet "AquaPure Products" (54 products)

## Stack

| Purpose | Tool | Status vs. PDF suggested stack |
|---|---|---|
| Workflow + scheduler | **n8n (Docker)**, Schedule Trigger `0 12 * * *` in Asia/Kolkata | As suggested |
| Product list + posting log | **Google Sheets** (n8n Google Sheets node, OAuth2) | As suggested |
| Caption + hashtags + image prompt | **Groq API** (`openai/gpt-oss-120b`, JSON mode) | As suggested |
| AI product image | **Hugging Face**: `black-forest-labs/FLUX.1-schnell` Space (Gradio API, HF token) | Hugging Face, by another route (see below) |
| Public image hosting | **Cloudinary** (unsigned upload preset, delivered as JPG) | As suggested ("Cloudinary/ImgBB") |
| Publishing | **Meta Graph API** (`/media` → `/media_publish`) | As suggested |

### Alternatives used, and why
1. **Hugging Face Inference API → Hugging Face Space API (same model, same token).**
   The serverless Inference Providers API now returns `402 Payment Required – "Purchase pre-paid credits to continue using Inference Providers"` for free accounts, for every provider (hf-inference, fal-ai, …).
   The free FLUX.1-schnell Space on Hugging Face runs on ZeroGPU, which comes with free daily GPU time for any HF account. So we call its Gradio API with the same HF token.
   Cost is ₹0, and both the image model and the platform are still Hugging Face.
2. **ImgBB → Cloudinary.** The ImgBB API returned `"Imgbb is currently down for maintenance"` during development. Cloudinary is the other host the PDF lists.
   It also turns FLUX's WebP output into the **JPG** that Instagram requires (`f_jpg` URL transform).
3. Cloudflare Workers AI was tried as an image backup, but its free daily allowance ran out after one image, so it is not used.

## How the workflow runs (14 nodes)
```
Schedule (12:00 IST daily) ─┐
Manual Test Run ────────────┴─► Read Products (Sheets) ► Pick Product (first row with empty "posted")
 ► Groq AI (caption + hashtags + image prompt, JSON) ► Parse AI Output
 ► HF FLUX – Generate Image ► HF FLUX – Get Result ► Extract Image URL
 ► Cloudinary upload ► Instagram Create Media ► Wait 15s ► Instagram Publish
 ► Get Post Link ► Mark as Posted (writes "date | permalink" back to the Sheet)
```
- The product rotates each day: the workflow picks the next row whose `posted` column is empty. When all 54 have been posted, it starts again from the one posted longest ago.
- The image prompt always ends with *"no text, no logos, no watermark"*, so the model does not draw made-up brand names on the product.
- The Instagram token is a **Page access token, made from a long-lived user token**, so it never expires.

## Setup
1. Install Docker Desktop, then run `docker compose up -d` in this folder. n8n opens at http://localhost:5678.
2. Fill in `.env`: GROQ_API_KEY, HF_TOKEN, CLOUDINARY_CLOUD_NAME, CLOUDINARY_UPLOAD_PRESET, IG_USER_ID, IG_ACCESS_TOKEN.
3. In n8n, create a **Google Sheets OAuth2** credential.
4. Import `workflow/aquapure-daily-instagram.json`, select the credential in the two Sheets nodes, then **Publish**.

Secrets live only in `.env`, which n8n reads as environment variables (`$env.*`). None are stored inside the workflow JSON.
