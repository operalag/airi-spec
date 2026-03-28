# AIRI — AI Readiness Index

## Open Specification v1.0

**Author:** Operal AG, Zug, Switzerland
**Date:** March 2026
**License:** CC BY-SA 4.0
**Status:** Draft for Public Comment

---

## 1. Abstract

The AI Readiness Index (AIRI) is an open standard for measuring how visible and accessible a website is to AI assistants, large language models (LLMs), and generative AI search engines. The AIRI Score quantifies whether AI systems can discover, parse, and accurately represent an organisation's digital presence.

As AI-driven search and advisory systems increasingly mediate how consumers, investors, and professionals discover services, the AIRI Score provides a transparent, reproducible metric for digital readiness in the age of generative AI.

---

## 2. Scope

AIRI measures **AI Visibility** — the degree to which a website's content is discoverable, parseable, and accurately representable by AI systems.

AIRI does **not** measure:
- Internal AI adoption or maturity
- AI governance or compliance
- Website quality for human visitors (UX/UI)
- SEO performance for traditional search engines

---

## 3. Scoring Model

### 3.1 Score Range

| Metric | Range |
|--------|-------|
| Dimension Score | 0–100 |
| AIRI Score (Overall) | 0–100 |

The AIRI Score is expressed as an integer from 0 to 100.

Example: **AIRI 74/100**

### 3.2 Dimensions

The AIRI Score is composed of **8 equally weighted dimensions**:

| # | Dimension | ID | Description |
|---|-----------|-----|-------------|
| 1 | **Crawlability** | `crawlability` | Can an AI crawler fully access the website? Checks for bot blocking, CAPTCHAs, JavaScript-only content, and page load behaviour. |
| 2 | **LLM Instructions** | `llms_txt` | Presence and quality of an `llms.txt` file. Evaluates whether the file contains structured links, descriptions, and contact information. 0 = absent, 50 = present but minimal, 100 = exemplary. |
| 3 | **Structured Data** | `structured_data` | Presence of JSON-LD / Schema.org markup. Checks for `Organization`, `LocalBusiness`, `Product`, `FAQPage`, `BreadcrumbList`, and other relevant types. |
| 4 | **Technical Foundation** | `technical_basis` | HTTPS, mobile optimisation, load time indicators, clean HTML, absence of critical errors. |
| 5 | **Content Quality** | `content` | Quality and depth of content for relevant queries. Evaluates whether products, services, and value propositions are clearly described with regional relevance. |
| 6 | **Crawler Access Policy** | `robots_txt` | Does the `robots.txt` allow AI crawlers (GPTBot, ClaudeBot, PerplexityBot, Google-Extended) access? 0 = all blocked, 50 = partial, 100 = open and correctly configured. |
| 7 | **Content Freshness** | `aktualitaet` | How current is the content? Checks for dates, news, blog posts, and identifiable last-update timestamps. |
| 8 | **Brand Clarity** | `marken_klarheit` | Is the brand clearly positioned? Is the USP evident? Would an AI system recommend this organisation for relevant queries? |

### 3.3 Calculation

The AIRI Score is the **arithmetic mean** of all 8 dimension scores, equally weighted:

```
AIRI = (crawlability + llms_txt + structured_data + technical_basis
        + content + robots_txt + aktualitaet + marken_klarheit) / 8
```

Result is rounded to the nearest integer.

### 3.4 Rating Bands

| AIRI Score | Band | Interpretation |
|-----------|------|----------------|
| 80–100 | **Excellent** | AI systems can fully discover and accurately represent this organisation |
| 60–79 | **Good** | Visible to most AI systems with some gaps |
| 40–59 | **Moderate** | Significant visibility gaps; AI responses may be incomplete or inaccurate |
| 20–39 | **Poor** | Largely invisible to AI systems |
| 0–19 | **Critical** | Effectively non-existent for AI-driven discovery |

---

## 4. Assessment Methodology

### 4.1 Data Collection

The AIRI assessment requires the following data inputs per website:

| Input | Source | Method |
|-------|--------|--------|
| Website content | Target URL | Automated web scraping (full page, not main content only) |
| Page metadata | Target URL | HTML `<title>`, `<meta name="description">` extraction |
| `robots.txt` | `https://{domain}/robots.txt` | Direct HTTP GET |
| `llms.txt` | `https://{domain}/llms.txt` | Direct HTTP GET |

### 4.2 Multi-Model Consensus

To ensure objectivity and reduce single-model bias, AIRI scores are determined by **consensus of at least 3 independent AI models**.

**Required models (v1.0):**
1. Anthropic Claude (Sonnet class or higher)
2. Google Gemini (Flash class or higher)
3. OpenAI GPT (4o class or higher)

Each model independently scores all 8 dimensions on a 0–10 scale. The consensus score per dimension is the arithmetic mean of all model scores, scaled to 0–100:

```
dimension_score = round(mean(model_1, model_2, model_3) × 10)
```

**Minimum requirement:** At least 2 of 3 models must return valid scores for the assessment to be considered valid. If only 1 model returns scores, the assessment is marked as `provisional`.

### 4.3 Scoring Prompt

Each model receives an identical system prompt and user prompt. The system prompt defines the 8 dimensions and their evaluation criteria (see Section 3.2). The user prompt contains the collected data (website content, metadata, robots.txt, llms.txt).

Models must return scores as structured JSON. Natural language responses are not accepted.

### 4.4 Benchmark Comparison

AIRI assessments may include an industry benchmark — the average score across a defined peer group. Benchmarks are:
- Calculated from all assessed organisations within the same industry and geography
- Updated at minimum monthly
- Reported alongside the individual score for context

---

## 5. Reproducibility

AIRI assessments are designed to be reproducible. Any implementation following this specification should produce scores within a **±5 point tolerance** for the same website, given:

- The same website content at the time of assessment
- Models from the same generation (e.g., Claude Sonnet 4.x, GPT-4o, Gemini 2.x)
- The same scoring prompt

Scores may vary over time due to:
- Changes in website content or configuration
- Model updates (new versions may score differently)
- Changes in AI crawler landscape

Each AIRI report must include:
- Assessment date
- Models used (with version identifiers)
- Specification version applied

---

## 6. Report Format

An AIRI assessment produces:

1. **AIRI Score** — Integer 0–100
2. **Dimension Scores** — 8 integers, each 0–100
3. **Rating Band** — Excellent / Good / Moderate / Poor / Critical
4. **Benchmark Comparison** — Industry average (if available)
5. **Detailed Report** — Per-dimension analysis with findings and recommendations

### 6.1 Machine-Readable Output

```json
{
  "airi_version": "1.0",
  "assessed_at": "2026-03-28T10:00:00Z",
  "domain": "example.com",
  "airi_score": 74,
  "rating_band": "Good",
  "dimensions": {
    "crawlability": 87,
    "llms_txt": 43,
    "structured_data": 60,
    "technical_basis": 83,
    "content": 90,
    "robots_txt": 77,
    "aktualitaet": 73,
    "marken_klarheit": 80
  },
  "models_used": [
    "anthropic/claude-sonnet-4",
    "google/gemini-2.5-flash",
    "openai/gpt-4o"
  ],
  "benchmark": {
    "industry": "Swiss Banking",
    "average_score": 66
  }
}
```

---

## 7. Limitations

1. **Model dependency:** Scores depend on the AI models used. Different model generations may produce different scores for the same content.

2. **Point-in-time assessment:** AIRI captures visibility at the moment of assessment. Websites change; scores should be reassessed periodically.

3. **Content language:** The current specification is optimised for websites in German, English, French, and Italian. Other languages may require adapted evaluation criteria.

4. **Not a security assessment:** AIRI does not evaluate data protection, security vulnerabilities, or regulatory compliance.

5. **Prompt sensitivity:** While the scoring prompt is standardised, different prompt engineering approaches may yield different results. Implementers must use the exact prompt specified in this document.

---

## 8. Governance

### 8.1 Versioning

The AIRI specification follows semantic versioning (MAJOR.MINOR):
- **MAJOR** changes (2.0, 3.0): New dimensions, changed calculation, breaking changes
- **MINOR** changes (1.1, 1.2): Clarifications, additional guidance, non-breaking additions

### 8.2 Contribution

This specification is published as an open standard under CC BY-SA 4.0. Contributions, feedback, and proposed changes are welcome via the public GitHub repository.

### 8.3 Reference Implementation

The reference implementation is maintained by Operal AG and available at:
- Assessment tool: [operal.tech](https://operal.tech)
- Specification: [GitHub](https://github.com/operalag/airi-spec)

---

## 9. Citation

When referencing AIRI scores in publications, reports, or communications:

> **Short form:** AIRI 74/100
>
> **Full citation:** AI Readiness Index (AIRI) Score 74/100, assessed [DATE] per AIRI Specification v1.0 (operal.tech)
>
> **Academic citation:** Operal AG (2026). AI Readiness Index (AIRI): Open Specification v1.0. Available at: https://github.com/operalag/airi-spec

---

## Appendix A: Scored AI Crawlers

The following AI crawlers are evaluated in the `robots_txt` dimension:

| Crawler | Operator | Purpose |
|---------|----------|---------|
| GPTBot | OpenAI | Training & search |
| OAI-SearchBot | OpenAI | Search features |
| ChatGPT-User | OpenAI | User browsing |
| ClaudeBot | Anthropic | Training & retrieval |
| anthropic-ai | Anthropic | General crawling |
| Google-Extended | Google | Gemini training |
| PerplexityBot | Perplexity | AI search |
| Amazonbot | Amazon | Alexa / AI |
| Bytespider | ByteDance | TikTok / AI |
| CCBot | Common Crawl | Open dataset |

## Appendix B: Dimension Scoring Guide

### B.1 Crawlability (0–100)

| Score | Criteria |
|-------|----------|
| 90–100 | All pages accessible, no bot blocks, SSR or pre-rendered content, fast response |
| 70–89 | Mostly accessible, minor JS rendering issues |
| 40–69 | Partial access, some pages blocked or JS-dependent |
| 10–39 | Significant portions inaccessible |
| 0–9 | Fully blocked or non-functional |

### B.2 LLM Instructions (0–100)

| Score | Criteria |
|-------|----------|
| 90–100 | `llms.txt` present with comprehensive structure: links, descriptions, contact, product info |
| 50–89 | `llms.txt` present but incomplete |
| 10–49 | Minimal or poorly formatted `llms.txt` |
| 0–9 | No `llms.txt` file |

### B.3–B.8

Analogous scoring guides apply to all remaining dimensions, following the pattern: what constitutes a 0, 50, and 100 for each dimension. Full scoring rubrics are maintained in the reference implementation.

---

*AIRI is an open standard. Anyone may implement it. Operal AG maintains the reference implementation and this specification.*
