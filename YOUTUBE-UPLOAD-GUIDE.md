# 🎬 YouTube Shorts Upload Guide

## Option 1: Manual Upload (Easiest)
1. Go to https://youtube.com/upload
2. Drag & drop each MP4 file
3. Add title, description, tags from the templates below
4. Set visibility to "Public"
5. Click "Publish"

## Option 2: YouTube Studio Bulk Upload
1. Go to https://studio.youtube.com
2. Click "Upload Videos"
3. Select multiple files at once
4. Fill in metadata for each
5. Publish all at once

## Option 3: API Upload (Advanced)
Use Google's YouTube Data API v3 with OAuth2:
```bash
pip install google-api-python-client google-auth-oauthlib
python upload.py
```

## Video Metadata Templates

### Shorts Batch 1-10
```
Title: I Replaced My ${prefix}s Sales Team With AI Agents | #Shorts
Description: 🤖 ${hook}

👉 Get started: https://www.gohighlevel.com/ai?fp_ref=pkp8t5

#AIAgents #B2BEcommerce #Automation #Shorts
Tags: ai agents, b2b ecommerce, automation, ai agent swarms
```

### Upload Schedule
- **Day 1-7:** Upload 10 shorts/day at 12PM EST
- **Day 8-14:** Upload 5 shorts/day at 5PM EST
- **Day 15+:** Upload 2-3 shorts/day at 9PM EST

## Important Settings
- ✅ Category: Science & Technology
- ✅ Made for Kids: No
- ✅ Paid Promotion: No
- ✅ Allow Comments: Yes
- ✅ Shorts: Yes (auto-detected from 9:16 ratio)

## Download Videos
All videos are in: `/tmp/techmind-shorts/output/`
Archive: `/tmp/techmind-shorts/output/techmind-shorts.tar.gz`
