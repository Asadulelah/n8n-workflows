# 1. Email Writer Air

## The Problem
You spend hours researching prospects, crafting personalized emails, and still get terrible reply rates. Manual cold outreach doesn't scale, and generic templates get ignored.

## The Solution
Email Writer Air is a fully automated cold email pipeline that researches your prospects, understands their business, and writes hyper-personalized email sequences — all without you lifting a finger.

## How It Works
1. **Pull prospects** from your Airtable CRM
2. **Scrape their LinkedIn** profile automatically via Apify — job title, company, experience, skills
3. **AI Research Agent** searches the web for recent company news, funding rounds, product launches, and relevant context
4. **Prospect Analyst** identifies pain points, opportunities, and the best angle for outreach
5. **Email Writer (Claude 3.7 Sonnet)** crafts a complete email sequence — main email + follow-ups — uniquely tailored to each prospect
6. **Everything saved** back to Airtable, ready to send

## What Makes This Different
- Uses **3 separate AI agents**, each specialized for a different task (research, analysis, writing)
- Emails are based on **real data** — LinkedIn profiles and live web research — not generic templates
- Claude 3.7 Sonnet writes emails that actually sound human
- Fully automated loop — process 10 prospects or 1,000 with the same workflow

## Who This Is For
- Agency owners doing outbound lead generation
- Sales teams that need personalized outreach at scale
- Freelancers and consultants looking to book more calls
- Anyone tired of writing cold emails manually

## Tech Stack
n8n, Airtable, Apify, Tavily, Google Gemini, Claude 3.7 Sonnet (OpenRouter)

---

# 2. Viral Script Analyser

## The Problem
You watch viral Reels, TikToks, and Shorts and wonder — *why did this blow up?* You try to reverse-engineer what works, but you're guessing. You don't have a systematic way to break down viral content psychology.

## The Solution
A Telegram bot that takes any video URL, transcribes it, and delivers a full AI-powered breakdown of the viral psychology behind it — hooks, retention patterns, emotional triggers, CTAs, and content structure.

## How It Works
1. **Send a video link** to your Telegram bot (Instagram Reel, TikTok, YouTube Short)
2. The system **downloads the video** and **transcribes the audio** using Groq's Whisper model
3. An **AI analysis agent** breaks down the transcript for viral patterns
4. You get a **detailed report** sent right back to you in Telegram
5. Every analysis is **saved to Airtable** so you build a library of viral patterns over time

## What You Get In Every Analysis
- Opening hook breakdown — what grabs attention in the first 3 seconds
- Retention techniques — how they keep viewers watching
- Emotional triggers — what psychological buttons they're pressing
- Call-to-action effectiveness — how they drive action
- Content structure patterns — the framework behind the virality

## Who This Is For
- Content creators who want to study what works
- Social media managers analyzing competitor content
- Video editors looking to improve retention
- Anyone who wants to decode viral content systematically

## Tech Stack
n8n, Telegram Bot, Groq Whisper, Google Vertex AI, Airtable

---

# 3. Content Machine

## The Problem
Creating consistent, high-quality social media content takes forever. You need to research topics, write posts, create images, get approval, and publish — and that's just for ONE post.

## The Solution
Content Machine automates the entire pipeline from YouTube research to published X/Twitter post. Give it a topic, and it searches YouTube, transcribes relevant videos, mines key insights, writes engaging posts, generates images, gets your approval via Slack, and publishes.

## How It Works
1. **Input a topic** via chat
2. The system **searches YouTube** for relevant videos on that topic
3. An **AI Curator** evaluates each video for quality and relevance
4. Relevant videos are **transcribed** and the content is extracted
5. A **Topic Miner** identifies the best angles for X/Twitter posts
6. A **Research Agent** enriches those angles with real-time web data
7. The **Post Composer** writes engaging, platform-optimized posts
8. An **Image Generator** creates custom visuals using DALL-E
9. The draft goes to **Slack for your approval** — you stay in control
10. Once approved, it **publishes directly to X/Twitter**

## What Makes This Different
- **6 specialized AI agents** working together in a pipeline
- **Human-in-the-loop** — nothing posts without your approval
- Goes from raw YouTube content to finished social post automatically
- AI-generated images tailored to each post
- Builds a Google Doc review trail for every piece of content

## Who This Is For
- Content creators who want to post consistently without burnout
- Social media managers handling multiple accounts
- Thought leaders who want to repurpose video content into posts
- Marketing teams that need a scalable content pipeline

## Tech Stack
n8n, Google Gemini, OpenAI (DALL-E), Tavily, Google Docs, Slack, X/Twitter API

---
