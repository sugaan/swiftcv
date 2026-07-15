# SwiftCV — free resume builder

Client-side resume builder: live paper preview, unlimited experience/education
entries, ATS-friendly single-column layout, watermark-free PDF via print-to-PDF,
localStorage autosave. One HTML file, no dependencies.

## Deploy free (GitHub Pages)

```bash
cd ~/swiftcv
gh repo create swiftcv --public --source=. --push
gh api repos/{owner}/swiftcv/pages -X POST -f 'source[branch]=main' -f 'source[path]=/'
```

Base URL in meta tags assumes `ksugaan.github.io/swiftcv` — sed-replace if different.

## How it makes money

- **Differentiator**: most resume builders paywall the PDF at the last step.
  "Actually free, no watermark" converts frustrated searchers.
- **Affiliates** (strong niche): resume review services (TopResume pays ~$25–60
  per review purchase), job boards, interview-prep courses, LinkedIn Learning.
- **AdSense**: job-search intent monetizes well.
- Sibling pages later: cover letter builder, resume templates by profession,
  "resume keywords for X" articles.

## SEO

Ships canonical URL, OG tags, JSON-LD (WebApplication + FAQPage), visible FAQ,
h1, sitemap.xml, robots.txt. Submit the sitemap in Google Search Console after
deploy.
