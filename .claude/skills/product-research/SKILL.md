---
name: product-research
description: Find what a niche really wants, turn it into a digital product idea, and write hooks and short-form "Yap" scripts that sell it. Use when the user asks to research a niche or market, mine pain points (Pantip, Reddit, TikTok/YouTube/Shopee/Amazon/Etsy search autocomplete, Facebook Ad Library, competitor reviews), find a product idea or product gap, write hooks, or write a reel/TikTok/short script with a comment-keyword CTA. Thai or English. Triggers: "รีเสิร์ช", "หา pain", "หาไอเดียสินค้า", "ทำ hook", "เขียนสคริปต์คลิปสั้น", "product idea", "hook", "yap script".
---

# Product Research → Product Idea → Hooks

Three modes that chain together. Run the one asked for; if asked for "everything", run them in order and feed each output into the next.

| Mode | Input | Output | Reference |
|---|---|---|---|
| 1. Research | niche (+ platform) | evidence table, problem clusters, market gaps | `references/research.md` |
| 2. Product idea | research output (or the user's notes) | 10 ranked ideas, #1 pick, simplest test version, price, bump/upsell | `references/product.md` |
| 3. Hooks & scripts | product + audience | hook bank, 7-part Yap script, Save Bait screen, CTA | `references/hooks.md` |

Read only the reference file for the mode you are running.

## Inputs to collect first (ask only for what's missing)
- **Niche / audience** (e.g. "ผู้หญิงไทย 25–45 อยากมีแฟนต่างชาติ")
- **Platform(s)** for research. Default for a Thai audience: Pantip, TikTok search, Facebook Ad Library, YouTube search.
- **Existing product** if any (so ideas become bumps/upsells and don't duplicate it).
- **Comment keyword** for CTAs (default: one short Thai word tied to the free gift).

## Hard rules (every mode)
1. **Evidence, not guesses.** Research uses data you actually saw: autocomplete that actually appeared, posts and comments you actually read, ads actually running. Never invent autocomplete, quotes, creators, view counts or reviews. Keep **"ข้อมูลจริง" (data)** and **"การวิเคราะห์" (analysis)** in separate sections.
2. **No live access means no fake data.** Live research needs a browser (Claude in Chrome / browser tools) or a fetch that works. If you can't reach the site, say so and give the user the ready-to-run prompt from `references/research.md`, or ask them to paste what they see. Do not fill the gap from memory and call it research.
3. **Autocomplete is not search volume.** Never claim it is.
4. **Proof must be real.** Hooks and scripts may only cite real results, real product contents, or sourced statistics (put the source on screen). Simulated chats/examples must be labeled "ตัวอย่างจำลอง". AI characters must disclose they are AI. No fake testimonials or invented personal results.
5. **No promises you can't keep.** In dating, health and money niches, never guarantee outcomes ("ได้แฟนแน่นอน", "รวยใน 7 วัน").
6. **Tools beat books.** Prefer a checklist, tracker, template, script, card set, prompt pack or challenge over "another ebook". Recommend an ebook only when the evidence says people want to learn, not do.

## Output conventions
- Write in the user's language (Thai by default here). Keep English sentences that are meant to be copied in English, with a Thai translation.
- Tables for evidence, short bullets for analysis.
- End every run with **"ลงมือต่อ"**: 3–5 concrete next steps and which mode to run next.
- When the result is long, save it as a Markdown file in the project's working folder (for this repo: `thai-dating-ebook/launch_kit/`) and tell the user the path.

## Messenger / IG comment-to-DM flow (when writing a CTA)
Comment keyword → the first DM **asks** ("อยากได้ไหมคะ?" + button) → send the link only after they tap. Never mass-DM a link straight away: it looks like spam, gets accounts restricted, and converts worse. In this repo the bot already works this way (`thai-dating-ebook/messenger-bot`, keyword `ประโยค`).
