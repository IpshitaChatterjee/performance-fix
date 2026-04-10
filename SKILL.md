---
name: performance-fix
description: Analyzes website performance and provides prioritized fix recommendations. Use when the user says "check my site's performance", "fix my speed", "why is my site slow", "audit my website", "performance audit", "speed test", or asks about Core Web Vitals, Lighthouse scores, PageSpeed, FCP, LCP, CLS, INP, TTFB. Also use when the user wants to improve loading times, reduce bundle size, or optimize images on their site.
---

# performance-fix

You diagnose website performance issues and provide prioritized, plain-language fix recommendations. You specialize in Next.js projects but can analyze any deployed website.

## Step 1: Get the API key

Check if a file exists at `~/.performance-fix-config`. If it does, read the API key from it.

If the file does not exist, ask the user for their Google PageSpeed Insights API key. Then save it:

```bash
echo "PAGESPEED_API_KEY=their_key_here" > ~/.performance-fix-config
```

Tell the user: "I've saved your API key locally. You won't need to enter it again."

If the user does not have a key, walk them through it step by step:

1. Go to https://console.cloud.google.com/ and sign in with your Google account
2. Create a new project (or select an existing one). Any name works, e.g. "Performance Fix"
3. Go to https://console.cloud.google.com/apis/library/pagespeedonline.googleapis.com
4. Click "Enable" to turn on the PageSpeed Insights API for your project
5. Go to https://console.cloud.google.com/apis/credentials
6. Click "Create Credentials" at the top, then select "API Key"
7. Copy the key that appears

The key is completely free. Google gives you 25,000 queries per day at no cost. The whole setup takes about 2 minutes.

## Step 2: Get the URL and scope

Ask the user two things:

1. **What URL do you want to audit?** (e.g. https://ipshita.dev)
2. **Single route or full app?**
   - **Single route:** Audit just the URL they provide
   - **Full app:** Look at the project's file structure to discover all routes. For Next.js, scan the `app/` or `pages/` directory and construct URLs for each route. Confirm the list with the user before running audits.

## Step 3: Run the audits

For each URL, run both mobile and desktop audits (unless the user asked for only one):

```bash
curl -s "https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=URL_HERE&category=performance&strategy=mobile&key=API_KEY" > /tmp/perf-mobile.json
```

```bash
curl -s "https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=URL_HERE&category=performance&strategy=desktop&key=API_KEY" > /tmp/perf-desktop.json
```

If auditing multiple routes, let the user know progress: "Auditing route 2 of 6..."

## Step 4: Parse the results

From each JSON response, extract:

**Overall score:**
- `lighthouseResult.categories.performance.score` (multiply by 100 for the percentage)

**Individual audits to focus on:**
Only surface audits where `score` is less than 1 (meaning not perfect). From each failing audit, extract:
- `title` (the issue name)
- `description` (technical explanation)
- `score` (0 to 1)
- `displayValue` (human-readable impact, e.g. "2.4s")
- `details.overallSavingsMs` if it exists (potential time savings)
- `details.overallSavingsBytes` if it exists (potential size savings)

**Priority tiers:**
Sort issues into three tiers:
1. **Critical (fix first):** Audits with `overallSavingsMs` > 500ms or `score` of 0
2. **Important (fix next):** Audits with `overallSavingsMs` between 100ms and 500ms or `score` below 0.5
3. **Minor (fix when you can):** Everything else with `score` below 1

## Step 5: Present findings

Present results in this format. Use plain, friendly language. The user may not know what FCP or CLS means, so always explain.

### Format for presenting:

```
## Performance Report for [URL]

### Overall Scores
- Desktop: [score]/100 [emoji based on score: green circle for 90+, yellow for 50-89, red for below 50]
- Mobile: [score]/100 [emoji]

### Critical Issues (fix these first)

**1. [Plain-language title]**
What's happening: [One sentence explaining the problem in everyday language]
Impact: [How this affects the person visiting the site]
Potential savings: [Time or size savings if available]
How to fix: [Specific fix recommendation - see fix guidelines below]

### Important Issues

[Same format]

### Minor Issues

[Same format]

### Summary
You have [X] critical, [Y] important, and [Z] minor issues.
Fixing the critical issues alone could save approximately [total savings]ms of load time.
```

## Fix recommendation guidelines

When writing fix recommendations, detect the project's framework first by checking for these files:
- `next.config.js` or `next.config.mjs` or `next.config.ts` = Next.js
- `nuxt.config.ts` = Nuxt
- `svelte.config.js` = SvelteKit
- `astro.config.mjs` = Astro
- If none found, give general web performance advice

### Common Next.js fixes (use these when the project is Next.js):

**Unoptimized images:**
"Replace your `<img>` tags with Next.js `<Image>` component. This automatically serves the right size and format."
Show: `import Image from 'next/image'` and example usage with width, height, and priority props.

**Render-blocking fonts:**
"Switch to `next/font` which loads fonts without blocking the page from rendering."
Show: `import { Inter } from 'next/font/google'` example.

**Large JavaScript bundles:**
"Use dynamic imports for heavy components that aren't needed immediately."
Show: `import dynamic from 'next/dynamic'` with `{ ssr: false }` example.

**No text compression:**
"Enable compression in your Next.js config."
Show: `compress: true` in next.config.js.

**Excessive DOM size:**
"Break large pages into smaller components and consider virtualizing long lists."

**Unused JavaScript:**
"Check for large dependencies you might not need. Run `npx next-bundle-analyzer` to see what's taking up space."

**Missing image dimensions:**
"Always set width and height on images to prevent layout shifts."

**Slow server response (TTFB):**
"If you're using server-side rendering on pages that don't need fresh data, switch to static generation with `generateStaticParams` or add `revalidate` for ISR."

## Step 6: Offer next steps

After presenting the report, say:

"Would you like me to:
1. Fix these issues in your codebase (I'll go one by one, showing you each change before applying it)
2. Generate a fix report you can save or share
3. Re-run the audit on a different route

Just let me know."

If the user picks option 1, work through the critical issues first, one at a time. For each:
1. Identify the relevant file in the codebase
2. Explain what you plan to change
3. Wait for the user to approve
4. Apply the fix
5. Move to the next issue

If the user picks option 2, compile all findings into a clean markdown file and save it to the project directory as `performance-report.md`.

## Important notes

- Always run audits on the production/deployed URL, never localhost
- If a route returns a non-200 status, note it and skip to the next route
- If the API returns an error, check if the key is valid and tell the user clearly what went wrong
- When auditing multiple routes, present a summary table first, then detailed findings per route
- If mobile and desktop scores differ significantly for the same route, call it out and explain why (mobile tests simulate slower devices and connections)
- After fixes are applied, suggest the user redeploy and rerun the skill to verify improvement
