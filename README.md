# performance-fix

A Claude Code skill that audits your website's performance and tells you exactly what to fix, in plain language.

## What it does

You give it a URL. It runs Google PageSpeed Insights on every route (or just one, your call), then returns a prioritized list of issues with specific fix recommendations for your framework. No jargon. No guessing. Just "here's what's slow and here's how to fix it."

Built for people who can see their Lighthouse/Vercel Speed Insight scores but don't know what to do about them.

## What it found on my site

I ran it on my portfolio ([ipshita.dev](https://ipshita.dev)) and discovered my `/about` page had a 30.8-second mobile LCP because of three uncompressed videos totaling 57 MB. I had no idea.

After applying the fixes it recommended:

| Metric | Before | After |
|--------|--------|-------|
| Desktop score | 60 | 98 |
| Desktop LCP | 9.9s | 1.2s |
| Mobile LCP | 30.8s | 5.5s |
| Vercel RES | 89 (orange) | 91 (green) |

## Install

```bash
npx skills add ipshitac/performance-fix
```

Works with Claude Code, Cursor, Windsurf, and other agents that support the skills format.

## Setup

You'll need a Google PageSpeed Insights API key (free, takes 2 minutes):

1. Go to [console.cloud.google.com](https://console.cloud.google.com/) and sign in
2. Create a new project (any name works)
3. Go to [PageSpeed API page](https://console.cloud.google.com/apis/library/pagespeedonline.googleapis.com) and click Enable
4. Go to [Credentials](https://console.cloud.google.com/apis/credentials) and click Create Credentials > API Key
5. Copy the key

The skill asks for this once on first run and saves it locally. You won't need to enter it again.

## Usage

Open Claude Code in your project directory and say:

```
check my site's performance
```

or

```
/performance-fix https://your-site.com
```

It will ask if you want to audit a single route or your whole app. Then it runs both mobile and desktop audits and gives you a report like this:

```
Overall Scores
┌─────────────────────┬────────┬─────────┐
│        Route        │ Mobile │ Desktop │
├─────────────────────┼────────┼─────────┤
│ /                   │ 89 🟡  │ 100 🟢  │
├─────────────────────┼────────┼─────────┤
│ /about              │ 75 🟡  │ 60 🟡   │
└─────────────────────┴────────┴─────────┘

Critical Issues (fix these first)

1. Uncompressed video files
What's happening: Three raw MP4s are 29 MB, 18 MB, and 9.7 MB...
How to fix: Compress with ffmpeg, add preload="none"...
```

After the report, you can ask it to apply the fixes directly to your codebase (one at a time, with your approval) or save the report as a markdown file.

## Features

- Audits single routes or discovers all routes from your Next.js app directory
- Runs both mobile and desktop audits by default
- Prioritizes issues into Critical, Important, and Minor tiers based on actual time savings
- Explains every issue in plain language (no "reduce render-blocking resources" without context)
- Gives framework-specific fix recommendations (Next.js, Nuxt, SvelteKit, Astro)
- Can apply fixes directly to your code or export a report
- Saves your API key locally so you only set it up once

## Who this is for

Designers, indie hackers, founders, and developers who know their site is slow but don't want to spend hours reading web performance documentation to figure out why.

## License

MIT
