# Automated AI YouTube Video Generation & Publishing Pipeline (n8n)

A two-part end-to-end video automation system built in **n8n** (`Part 1: Youtube Automation` and `Part 2: YT Automation`) that generates scripts, splits narration into timed segments, creates scene visuals and voiceovers, merges audio and video via FFmpeg API, and uploads the finished video to **YouTube**.

## 🎯 Problem Solved
Creating short/faceless videos manually requires juggling scripting, prompt writing, image generation, voiceover synthesis, media rendering, and uploading. This pipeline automates the entire production flow from topic ideation to YouTube publishing using modular workflows and asynchronous webhook callbacks.

## 🏗 System Architecture

```text
[Part 1: Ideation, Assets & Async Video Trigger]
Manual Trigger ─► Ideator (GPT-4o-mini JSON) ─► Script Builder
       │
       ├──► Code Node (Split into ~6s Chunks) ─► Prompt Generator (GPT-4o-mini)
       │         └─► Generate Image (gpt-image-1-mini) ─► Google Drive Upload & Share
       │               └─► Kling AI Image-to-Video API (with Webhook Callback URL)
       │
       └──► Audio Generator (ElevenLabs) ─► Upload script_audio.mp3 to Google Drive


[Part 2: Callback Handling, Merge & YouTube Upload]
Webhook (POST) ─► Kling Status Check ─► IF (task_status == "succeed")
       │
       ▼
Download Asset (Google Drive) ─► fal.ai FFmpeg Merge Audio/Video
       │
       ▼
Poll/Check Status ─► Fetch Final Output ─► Download Video File ─► YouTube Upload

✨ Key Engineering Highlights
Structured JSON Script & Metadata Generation: Uses gpt-4o-mini in JSON mode to generate Script (Intro, Base, CTA), Title, and Description.

Timed Chunking via Custom JavaScript: Calculates words per 6-second segment (2.5 words/sec * 6s) with start/end timestamps so each visual segment aligns cleanly with narration pacing.

Scene-Specific Visual Prompting: Converts each script chunk into concrete visual prompts tailored for AI image/video generation while avoiding text/hand artifacts.

Asynchronous Media & Callback Architecture: Triggers Kling AI video generation with a webhook callback_url, then handles completion status checks, audio-video merging via fal.ai FFmpeg API, file download, and YouTube upload.

🛠 Tech Stack
Workflow Orchestration: n8n (Webhook, Code/JavaScript, IF, Google Drive, YouTube, HTTP Request nodes)

LLM & Image Generation: OpenAI (gpt-4o-mini, gpt-image-1-mini)

Voice Synthesis: ElevenLabs Text-to-Speech (eleven_multilingual_v2)

Video & Media Processing: Kling AI (image-to-video), fal.ai FFmpeg API (merge-audio-video)

Storage & Publishing: Google Drive, YouTube Data API (via n8n YouTube node)

📁 Repository Files
Part1_ Youtube Automation (1) (1).json — Script generation, 6-second chunking, image/audio creation, and Kling AI video request.

Part 2_ YT Automation (1) (1).json — Webhook callback receiver, status check, audio-video merge, and YouTube upload.

🔒 Security & Configuration
Replace any placeholder API keys, bearer tokens, webhook URLs, and credentials with your own n8n Credentials or environment variables before running.

Never commit live production keys or private media files to public repositories.
