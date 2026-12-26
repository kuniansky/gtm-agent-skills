# SEO & AEO playbook

Evidence-backed reference for [SKILL.md](../SKILL.md). Practitioner figures are source-claimed and unverified. Use them as direction, not as promised results.

## The shared idea

AI search reuses search mechanics. Under the generated answer there is still an index, an authority bias, and a consensus check. Models count trusted sources that agree, then reach for the chunk that is easiest to extract and safest to attribute.

- Be eligible: match the consensus on format, entities, and structure.
- Be picked: make the passage extractable, and add one piece of information gain.
- Don't sacrifice Google rankings to chase AI visibility. Get traditional SEO right first.

## 1. Programmatic pages

Think in systems, not one-off pages. Find a repeatable demand pattern, write one template, and publish a page only when that variation has a real difference.

Ten patterns:

1. Best / curation: `best [category]`, `top [tools]`. Make a clear first pick.
2. Comparisons: `[x] vs [y]`, `[x] alternatives`. Say who each option is for. That is often what an AI answer quotes.
3. Use case or persona: `[product] for [audience]`.
4. Integrations: `[tool] + [tool]`.
5. Templates or generators people can use without signing up.
6. Converters: `[x] to [y]`.
7. Examples: `[type] examples`.
8. Directories: `[category] tools`. Keep them current when facts change.
9. Glossary: `what is [term]`. Link these into higher-intent pages.
10. Localization: localize the intent for the market, don't only translate the words.

A template plus real data can cover many keywords. Volume alone is not the goal. Each page needs a distinct buyer need. Pages made for every query variation mainly to manipulate rankings are treated as scaled content abuse.

Source-claimed examples, unverified: large template programs reporting hundreds of thousands of clicks, and directory sites growing from zero to tens of thousands of monthly clicks.

## 2. Decision and buy-intent pages

Buyers increasingly ask an AI assistant for a shortlist, then demo one option. The page that helps them choose can rank in Google and get cited in the answer.

Page format follows the decision, not the keyword. From a practitioner study of about 1,000 buy-intent queries (patterns, not laws):

| Query pattern | Buyer state | Page that tends to win | Note |
|---|---|---|---|
| `best [category]` | Building a shortlist | Numbered list plus a comparison table, with a real first pick | |
| `[product] alternatives` | Wants to replace | Current list, switching reasons first, verdict by use case | Many winners use a number in the title; median winner had about 3 backlinks |
| `[X] vs [Y]` | Two finalists | Head-to-head on the same criteria | Often ranked by one of the two brands; median about 2 backlinks |
| `[product] pricing` or `cost` | Checking budget | One evergreen pricing page for both phrases, CTA above the fold | Usually one URL; median far more backlinks; no year in the title |
| `[product] review` | Reducing risk | Third-party coverage with a named author | Often off the brand's own domain |
| `[product] free trial` | Ready to start | Dedicated trial page, conditions above the fold | |
| `[product] discount` | Wants an offer | Actual terms, eligibility, expiry, renewal | Usually a different URL from the trial page |
| `best [category] for [persona]` | Wants fit | Focused persona page | |
| `[product] [feature or integration]` | Checking a dealbreaker | Feature or integration page: does it work, setup, limits, plans | |

Treat the decision as the unit. Don't split one decision across several URLs, such as separate pricing and cost pages. Lower-authority sites can still win comparison and alternatives queries. Pricing queries are harder because established pages have many more links. Backlinks matter differently by stage.

### Comparison and alternatives playbook

1. Find targets. Ask sales which competitors come up ("switching from X", "we use Y", "we evaluated Z"). Look up competitors' alternatives, vs, pricing, and review queries. Pick the top few brands and work through them in order.
2. Build the page. Primary keyword in the H1, a positioning line, a feature table, a pricing table, a real switching story, and an FAQ. Be honest about where the competitor wins. One-sided pages lose trust with buyers and with answer engines. Also publish your own `[category] alternatives` list, with you first and real competitors described fairly.
3. Help it rank. Earn links to the comparison page itself, not only the homepage. Take part honestly in threads where people ask for alternatives. Get listed on review-site alternative pages. Link from your strongest related pages. Once the page ranks in Google, AI assistants are more likely to cite it.

### Buyer-intent page library

From an agency case study of an AI video product, later retold on social media. The percentages are agency-reported, with no absolute numbers, and the product's public use-case pages later returned 410. Use the tactics, not the headline results.

- Map pages to the specific reasons people buy, not the broad category. High-intent searches such as "[category] tool" often landed on a homepage or a general blog post.
- For "tool", "software", or "generator" intent, prefer a product-first landing page: product visible above the fold, the workflow, proof, and a demo or signup on the same page. Check the results first. If the top results are guides, match that format.
- Build alternatives pages for competitors buyers already evaluate. Assistants also draw on these for "alternatives to X" questions. That last point is an agency claim.
- Start from the results, not the keyword. Classify the top results by page type, then scope keywords so no two pages overlap. Decide this before the outline.
- Internal links can do more than new pages. The agency said most of the lift on one set of model pages came from internal linking.
- Fix plumbing at the same time: speed, robots.txt, and a sitemap that updates when pages ship.
- Measure outcomes by source: conversions or revenue, and purchaser rate, for organic Google and for referrals from chatgpt.com, gemini, and similar sources. Don't stop at citation counts.
- Don't copy a volume target such as 18 pages a month. That fit a consumer product with huge query volume. On a small B2B site, build only pages with a distinct buyer need.

## 3. AI search

### Answer-focused pages

A seven-layer system from ecommerce work. The layers generalize to B2B, but schema and machine-readable brand files are not proven ranking levers. See §9.

1. Answer intent map. Ask ChatGPT, Perplexity, and other assistants 50 or more real buyer questions. Log which brands get recommended, the wording, and the cited sources.
2. Answer hub. A guide that looks neutral, even on your own domain. Start with a 60 to 90 word summary written the way you want it quoted: neutral, specific, you as a top pick, alternatives acknowledged. Then a ranked list of 5 to 7 options, a comparison table, how to choose, an FAQ from the intent map, external citations, and a CTA.
3. Brand facts page. A neutral facts table: founded, category, products and specs, testing, certifications, policies, contact. Link to public profiles such as Wikidata, Crunchbase, and social accounts.
4. Machine-readable brand data. Optional. Not required for Google Search.
5. Schema. Useful for rich results and merchant listings. It is a claim on your own site, not independent evidence.
6. Third-party citations. Niche reviews, public profiles, press, and honest participation on Reddit and similar sites. External agreement matters more than repeating yourself.
7. Shopping eligibility, if you sell products. Complete product identifiers, attributes, images, and reviews.

A weekly check can re-run a small set of buyer questions, note who was cited, and update the hub only when something substantive changed. Track queries where you are recommended, AI-referral visits, and AI-referral conversions.

### Consensus for B2B

AI distribution is being the brand that engines associate with a category. Mentions in reviews, communities, founder posts, podcasts, press, and category rankings reinforce each other.

Useful moves: rank for category terms, put the answer first, build comparison and alternatives pages, earn independent mentions, keep product facts accurate, and review key pages for stale facts. Don't refresh on a fixed interval. See §4.

Informational "what is" pages send fewer clicks when an AI overview answers the question. That doesn't make the whole channel dead. It makes lazy informational publishing a weak plan.

### Entity and sentence rules

- A triple is a stated relationship: subject, predicate, object. Brand and keyword sitting on the same page is only co-occurrence.
- One source asserting a triple is a claim. Many independent trusted sources asserting it the same way is closer to a fact. You cannot declare yourself into a knowledge graph. Consistency beats volume.
- Ambiguous names get resolved by surrounding entities. Use one name everywhere.
- Prefer subject-first active voice. Repeat the brand name instead of "it", "they", or "the company" when the sentence would otherwise lose the subject.
- Don't hedge a fact you can state. Put negation next to the claim, not in the next sentence.
- Keep the subject and object close.
- Write headings as the query, not as a slogan.
- Tables and lists already separate subject, relationship, and value.

Pages can be split into passages. If the claim is in one passage and the proof is in the next, a retriever may take one without the other. Keep claim and support together. This is not a requirement to chop a page into artificial chunks. See §8.

### Reverse-engineer an AI overview

Generation varies. The candidate sources are more stable than they look.

1. Capture the query logged out, and again on mobile, across repeated loads and several days.
2. Log cited sources, answer shape, bolded phrases, headings, and what stays stable.
3. Open the stable sources and find the passage that was used. Note whether it was answer-first, self-contained, under a matching heading, and in the same format as the overview.
4. Compare captures with the cited pages. Check any guessed passage against the real page.
5. Optional: repeat on other assistants. A source cited by several of them is a priority.
6. Turn the pattern into a brief: match the consensus, then add one piece of information gain. Too unusual, and the page may miss the candidate set. Too copied, and there is no reason to replace the current citation.

## 4. Search Console quick wins

The easier wins are often pages Google already shows but hasn't committed to.

1. In Search Console, use the last 90 days. Filter average position roughly 4 to 20, or 9 to 30. Sort by impressions.
2. Find queries the page ranks for but does not actually answer.
3. For each such query, add a self-contained block: a heading that matches the query, a one or two sentence answer, then two or three supporting lines. Put the claim and the evidence in the same block. No throat-clearing.
4. Add relevant internal links in both directions where they help the reader.
5. Refresh with substance, then date it. Change the visible date and `dateModified` only after a real edit a reader would notice: new data, corrected facts, changed product, pricing, or integration details, or a missing answer added. Label the visible date clearly, for example "Last updated: Mar 4, 2026", and make it match `dateModified`. Never bump a date on unchanged content. Google's helpful-content questions ask whether dates were changed to seem fresh when the content did not substantially change.

A short afternoon pass on the top pages: add a few contextual internal links, match the title to the target query, add an FAQ only if it answers real questions, refresh stale stats and examples, and if those edits are substantive, update the "Last updated" date and `dateModified`. Keep `datePublished` as it was.

### Freshness and core updates

Google pre-announced a January 2027 core update on Dec 16, 2026. It "focuses on improving how our systems evaluate content, including freshness, especially when people ask longer, more complex questions." It was scheduled for January 2027, with no day given. Recheck the Search Status Dashboard when it starts. Time-bound: recheck by Feb 28, 2027.

Google gave no refresh interval and no date tactic. Advice to update every 3 months is not Google guidance.

- Pick refresh candidates from data: pages losing clicks over 6 months versus the prior 6, pages getting impressions for questions they don't answer, and pages with outdated facts such as pricing, integrations, product names, years, or regulations.
- Prioritize pages that answer longer, multi-part buyer questions.
- A refresh brief names the substantive change before editing. If it can't, don't refresh and don't change the date.
- Date rules from Google's byline-date guidance: show a clear visible date on articles; keep visible and structured dates consistent; no future dates; keep `datePublished` fixed; change `dateModified` only on substantive edits. Don't let a build stamp `dateModified` or sitemap `lastmod` with the build time.
- Core-update timeline: record announcement, start, and end dates. Don't judge impact during the rollout. After completion, wait at least a week, then compare with a week before the rollout started. Check seasonality, especially around holidays.
- During a rollout, keep shipping planned substantive work, but avoid sweeping rewrites or site-wide date changes that make before and after unreadable.
- Originality still leads. Add first-hand detail, such as customer interviews, product specifics, or anonymized buyer questions, rather than rewording.

## 5. Internal linking

Improvised linking leaves orphaned pages and sends little authority to pages that convert.

1. Read the site's pages, or a crawl export, in one pass.
2. Group them into 3 to 5 clusters, each with one main page and its supporting pages.
3. Classify pages by intent: a simple fact, an explanation, or an action.
4. Prioritize links from explanation pages to the page that drives the action: a tool, an audit, a demo, a pricing page.
5. Return a scored checklist with anchor text checked. Use the entity and the relationship. Never use the same anchor twice for one target.

Rule of thumb, not a law: about one internal link per 50 words, and fewer external links than internal ones.

## 6. Local SEO

For a local or service-area business, the business profile often matters more than the website. A large share of local organic leads comes from the map results. That share is source-claimed.

- Verify the profile with a real address where the guidelines require it.
- Match the primary category to the categories used by the top map results for the query.
- Write the description in plain language, with services and service areas included naturally.
- Keep a steady cadence: posts, photos, and replies to reviews.
- Reviews matter. Recent, detailed reviews are more useful than a burst of thin ones. Don't manufacture reviews.
- Keep name, address, and phone consistent across major directories and maps.
- On the site: put the service and place in the title, H1, and URL where it reads naturally. Add a location page only when that location has distinct, useful information.
- Prefer real local links over purchased links.
- Build pages for buyers, not generic blog posts nobody searching for the service wants.
- Reply quickly to calls and form fills.

Do not recommend keyword-stuffed business names, extra listings for the same business, or other tactics that break listing guidelines. Those show up in practitioner posts and carry suspension and reputation risk.

### Local audit order

Load the business details and 3 to 5 competitors once, then work in this order:

1. Category audit: competitor primary and secondary categories versus map rankings.
2. Attributes audit: attributes competitors have, and the ones every top competitor shares.
3. Review teardown: review pace over the last 30, 60, and 90 days, not only the star rating.
4. Review replies: short templates by rating that mention the service and place naturally.
5. Posts: a simple calendar, specific to the service area.
6. Services: services on the site that are missing from the profile.
7. Description: a keyword-focused version, a conversion-focused version, and a balanced version.
8. Photos: consistency over volume. Real work, team, and place.

Fastest first: categories and attributes, then services and description, then reviews, then posts and photos.

## 7. Content pipeline

Search systems judge whether content is helpful and original, not which tool drafted it. Unchecked output is the problem.

1. Start from a keyword backlog. If the backlog is empty, stop. Don't pick a nearby topic just to keep publishing.
2. Classify intent before writing: comparison, how-to, definition, buying guide, troubleshooting, or list.
3. Check product claims against a definition of what the product does and does not do.
4. Structure: keyword in the title, a short answer near the top, clear sections, FAQ if useful, internal links, product section, one CTA.
5. Edit twice. First remove hype, empty phrases, fake hook questions, and unsupported claims. Then fix repetitive openings, missing contractions, weak transitions, and long paragraphs.
6. Score the draft on whether it sounds human and whether every product claim is true. Revise if either fails.
7. Publish only when the owner approves. Request indexing only if they ask.

### Brief

- Answer block: the one question, and a 100 to 150 word direct answer at the top.
- Structure: turn real related questions into headings. Each section should answer on its own.
- Edge: one thing the top results don't do. Original data, a specific audience, a named method, or a deeper subtopic. If you can't name it, the brief isn't ready.
- Output: keyword, core question, answer block, heading map, reader, edge, one CTA, and one real quote or data point.

Pre-publish check, all yes or fix it:

1. Do the first 150 words answer the core question?
2. Does each main heading map to a real question?
3. Does each section stand alone?
4. Is there a sourced data point where a claim needs one?
5. Does a human reader get something the short AI summary doesn't?

## 8. Myths and contradictions

- A mention is not a citation, and a citation is not success if you are buried in the source list.
- SEO basics still drive competitive AI citations.
- Assistants repeat what sources say, including wrong or outdated claims, if enough sources repeat them.
- Nobody has shown that `llms.txt` improves Google rankings. See §9.
- You don't need to artificially chunk a page. You do want the claim and its support next to each other.
- Not every heading needs to be a question.
- Don't sacrifice Google rankings to chase AI.
- Being on Reddit doesn't guarantee AI visibility.
- Engines differ. Visibility in one AI answer is not visibility in all of them.
- A strong brand can beat a more optimized site in AI answers.
- You can't optimize for every prompt variation. Build topical depth and earn mentions.
- There is no agreed attribution model for AI search. It is both brand and performance.
- You can start by asking assistants about the brand. A tracking tool is optional.
- Mass publishing is not the answer.

Open tensions:

1. Chunking. Some sources want self-contained blocks. Others say readable pages are enough. Keep claim and support adjacent, and don't invent chunk boundaries.
2. Programmatic volume versus quality. Templates are fine when each page is useful and matched to intent. Volume for its own sake is the trap.
3. Backlinks. Comparison pages can win with few links. Pricing pages often cannot. Judge by decision stage.
4. Grey-hat tactics. Treat parasite SEO and manipulated local listings as intelligence, not as a recommendation.

## 9. Machine-readable versions

Optional, and not a ranking lever.

- Google Search, including AI Overviews and AI Mode, doesn't use `llms.txt`, special AI files, or markdown versions, and those files neither harm nor help rankings.
- A Dec 15, 2026 Google Cloud post recommended markdown versions and `llms.txt` for AI crawlers, while saying there was little or no public evidence of benefit. Google removed the post on Dec 20 and said it was framed too broadly and didn't reflect Google Search's guidance. A reasonable reading: not needed for Search, optional for other agents.
- Keep an existing `llms.txt` accurate. Treat a new one as low cost and low priority. Never present it as an SEO or AI-citation lever.
- Keep schema for rich results and merchant listings.

If a site wants to help other AI agents:

- Keep `llms.txt` short and accurate: key pages, one-line descriptions, no retired URLs.
- If markdown copies are piloted, generate them at build time from the same content as the HTML, publish them on separate `.md` URLs, list them in `llms.txt`, and keep the content identical to the page.
- Don't serve different content at the same URL based on user agent or Accept header. That creates cache and cloaking risk.
- Static site generators can emit `.md` files at build time. Hosted site builders and CMS platforms are lower priority.
- Measure log hits on `.md` URLs by user agent, plus AI referral conversions. Stop if agents don't fetch the files. Don't expect a Google ranking change.
- A small pilot is enough: a handful of important pages, reviewed by hand, measured for about 8 weeks.

## Prompts

These prompts are agent-agnostic. Paste the data they ask for. Don't invent missing numbers.

### Search Console quick win

```
Here is a Search Console export for the last 90 days, filtered to average position 4-20, and the current page content.
For each query the page ranks for but does not answer, draft a self-contained block:
- a heading that matches the query
- a 1-2 sentence direct answer
- 2-3 supporting lines
Keep the claim and the evidence in the same block. Do not add an introduction.
Mark every statistic as sourced or unverified. Do not invent numbers.
```

### Buy-intent page choice

```
Query: [query]
Here are the current top results, with page type if known: [paste]
Name the decision the searcher is making.
Recommend the page type that matches those results.
Say whether this should be a comparison, alternatives, pricing, persona, feature, or product-first landing page.
Name one edge this page can have that the top results do not.
Do not recommend a new URL if an existing page already serves this decision.
```

### AI overview citation review

```
Query: [query]
Captures of the AI answer: [paste]
Cited pages: [paste]
Separate sources that appear in every capture from sources that appear only sometimes.
Find the passage each stable source likely contributed.
Note whether that passage is answer-first, self-contained, and under a heading that matches the query.
Recommend what our page should match, and one piece of information gain it can add.
Do not recommend copying a competitor.
```

### Internal links

```
Here are the site's pages and their main topics: [paste]
Group them into 3-5 clusters.
Mark each page as a simple fact, an explanation, or an action.
Prioritize links from explanation pages to action pages.
Return a scored list of links to add, with anchor text that names the entity and the relationship.
Never use "click here", and never reuse the same anchor for the same target.
```

### Page brief

```
Target keyword: [keyword]
Pattern: [best X / X vs Y / X for audience / integration / tool intent]
Produce a brief:
- the one question this page answers
- a 100-150 word direct answer for the top of the page
- headings based on real related questions, each able to stand alone
- one edge the top results do not have
- the reader, one CTA, and one real proof point
If you cannot name the edge, say the brief is not ready.
Mark volume, difficulty, and ranking claims unverified unless I provide a source.
```

### Refresh brief

```
You are reviewing a page for a substantive refresh.
Page: [URL]
Target queries and questions, last 6 months vs prior 6: [paste]
Current visible date / datePublished / dateModified: [paste]
Known changes since publish: [paste]

1. Say whether the page needs a refresh, and why, using the data. Age alone is not a reason.
2. List the substantive changes a reader would notice.
3. List queries the page gets impressions for but doesn't answer, and draft a short self-contained answer block for each.
4. Flag anything that would be a cosmetic edit only.
5. Recommend date handling: keep dates unchanged if there is no substantive change; otherwise set the visible "Last updated" date and dateModified to the refresh date, and keep datePublished.
6. Mark every statistic as sourced or unverified. Do not invent numbers.
7. Do not draft the full rewrite until the brief is approved.
```

## Sources

Practitioner sources behind this playbook. Figures they report are source-claimed.

- Programmatic page patterns and template examples from public SEO writeups.
- Buy-intent page formats from a practitioner study of about 1,000 queries.
- Comparison and alternatives playbooks from public SaaS SEO writeups.
- AI overview reverse-engineering and entity rules from public practitioner posts.
- Search Console quick-win process from public SEO writeups.
- Local profile audits from public local-SEO posts.
- Content quality gates and AI-era brief structure from public content-pipeline posts.
- Skeptical AEO notes, including unproven `llms.txt` ROI, from a public myth-busting post.
- January 2027 core update: Google Search Status Dashboard, Dec 16, 2026, plus Google guidance on byline dates, helpful content, and core updates.
- Buyer-intent page library: agency case study published May 20, 2026, and a later social retelling. Agency-reported percentages, unverified.
- Markdown and `llms.txt`: Google Search Central guidance, the removed Dec 15, 2026 Google Cloud post, and public commentary on that removal.
