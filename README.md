# Job Search Digest Skill

A structured skill/prompt for turning an AI assistant into a daily job-search digest engine. It interviews you for your targets, searches multiple job boards, hard-filters to only recently-posted roles, builds a clean HTML email digest, optionally logs roles to a spreadsheet tracker, and can run automatically every day.

## What it does

- Collects your target roles, locations, seniority, and email up front
- Sets a hard freshness window (default 7 days) and enforces it as a strict filter, so stale roles never sneak into a "fresh" digest
- Searches the Y Combinator jobs board, LinkedIn, and a wide set of Google/ATS boards (Greenhouse, Lever, Ashby, Workable, Wellfound, BuiltIn, and more)
- Deduplicates across boards, assigns HIGH/MEDIUM/LOW priority, and optionally finds likely hiring contacts
- Assembles an HTML email digest and can append roles to a spreadsheet tracker
- Explains how to schedule a daily automated run

## The core design principle

Date discipline. The single most common failure mode for automated job digests is letting old postings pad out a digest that claims to be fresh. This skill treats the posted-date cutoff as a hard discard, not a sort order, and reports honest counts (including how many undated results were excluded).

## Using it

This skill was written for an agentic AI assistant with tool access. It references some tools that are environment-specific:

- **Apify** (LinkedIn scraping via `bebity/linkedin-jobs-scraper`)
- **Gmail** draft/send tools
- **Google Drive / Sheets** for the tracker
- A scheduling mechanism for the daily automated run

If your setup doesn't have these, the methodology still applies — swap in whatever search, email, and spreadsheet tools you have available. The board list, query patterns, freshness-filter logic, and digest structure are all tool-agnostic.

## Structure

```
.
├── SKILL.md      # the full skill definition (the substance)
└── README.md     # this file
```

## License

No license specified yet. Add one before sharing widely if you want to set reuse terms.
