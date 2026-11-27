<div align="center">

# Educative AI Content Studio

### Multi-stage AI pipelines for blogs, newsletters, course lessons and mobile courses

![Next.js](https://img.shields.io/badge/Next.js-14-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-2.5-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-Research-412991?style=for-the-badge&logo=openai&logoColor=white)

</div>

---

## Overview

An internal Next.js tool for generating persona-driven blogs, newsletters, course lessons, and mobile courses via multi-stage AI pipelines. Features real-time streaming, parallel image generation, and direct publishing to Educative CMS.

## Clone the repo

```bash
git clone https://github.com/Mian-Basam/Mobile-Course-Educative.git
cd Mobile-Course-Educative
```

## Run locally

```bash
cp .env.example .env.local   # fill in your API keys (see below)
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) — no login required.

## Required environment variables

Copy `.env.example` to `.env.local` and fill in:

| Variable | Description |
|---|---|
| `GEMINI_API_KEY` | Google Gemini — drives all text generation and review stages |
| `OPENAI_API_KEY` | OpenAI — used for web research (`gpt-4o-search-preview`) |
| `EDUCATIVE_FLASK_AUTH` | Cookie value for Educative CMS publishing (blog/newsletter) |
| `EDUCATIVE_COURSE_FLASK_AUTH` | Cookie value for course/collection API |
| `EDUCATIVE_AUTHOR_ID` | Your Educative author ID |

Optional model overrides (defaults shown):

```
GEMINI_MODEL_DEFAULT=gemini-2.5-flash
GEMINI_MODEL_REVIEW=gemini-2.5-flash
GEMINI_MODEL_TEXTGEN=gemini-2.5-pro
OPENAI_SEARCH_MODEL=gpt-4o-search-preview
```

## What's inside

| Tool | Route | Description |
|---|---|---|
| Blogs | `/blogs` | Generate and publish long-form technical blogs |
| Newsletter | `/newsletter` | AI-drafted newsletters with persona voice |
| Course | `/course` | Full course lesson generation from Educative collections |
| Mobile | `/mobile-course` | Flash-card mobile courses and bite-sized shorts |
| Pipeline Graph | `/graph` | Visual DAG of every pipeline stage |
| Personas | `/personas` | Manage author voice personas |
| Prompts | `/prompts` | Edit prompt templates for every pipeline stage |

---

<div align="center">

**Built by [Mian Basam Ahmad](https://github.com/Mian-Basam)** · Software Engineer & Tech Lead

[![Blog](https://img.shields.io/badge/Blog-mian--basam.github.io-222222?style=flat-square&logo=githubpages&logoColor=white)](https://mian-basam.github.io) [![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mian-basam-ahmad-68b997147/) [![GitHub](https://img.shields.io/badge/GitHub-Mian--Basam-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Mian-Basam)

<sub>If this project helped you, consider giving it a ⭐</sub>

</div>
