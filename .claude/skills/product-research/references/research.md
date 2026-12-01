# Mode 1: Research

Pick the platform(s), run the matching procedure, then write the combined output at the bottom.
If you have browser access, do it yourself. If you don't, hand the user the prompt block for that platform (they paste it into Claude in Chrome with the site open) and stop.

---

## A. Search autocomplete (TikTok / YouTube / Shopee / Lazada / Amazon / Etsy / Google)
The search bar shows what real people type. Let it lead.

1. Click the search bar, type the niche, **don't press Enter**. Record every suggestion.
2. Add natural modifiers one at a time: `ประโยค`, `วิธี`, `คู่มือ`, `เช็กลิสต์`, `เทมเพลต`, `แอป`, `สำหรับมือใหม่`, `หลอก`, `ภาษาอังกฤษ`, `ราคา`; marketplaces: `planner`, `tracker`, `workbook`, `template`, `printable`, `bundle`. Use only what a real shopper would type.
3. **Follow it deeper:** niche → suggestion → more specific suggestion → … until you hit problems, goals, audiences, product types, use cases.
4. **Alphabet expansion** on promising phrases: `[phrase] ก/ข/ค…` or `[phrase] a/b/c…`. Only on the branches that look promising.
5. On YouTube/TikTok also open the top 5–10 results and **read the comments**: questions, "ทำแล้วไม่ได้", "ขอ template", "ช่วยด้วย". Look for **content-to-product gaps**: the video explains WHAT, viewers still need help DOING it (template, checklist, script, tracker, worked example).

**Ready-to-run prompt (Thai):**
```
เป็นนักวิจัยสินค้าดิจิทัล เปิดช่องค้นหาของ [แพลตฟอร์ม] พิมพ์ "[ช่อง]" แต่ยังไม่กด Enter
จดคำแนะนำที่ขึ้นมาทั้งหมด แล้วไล่ต่อทีละคำที่น่าสนใจ (คำแนะนำ → คำที่เจาะขึ้น → ...)
ลองเติมคำ: [ช่อง] + ก ข ค ... / + วิธี / + เทมเพลต / + เช็กลิสต์ / + สำหรับมือใหม่
ถ้าเป็น YouTube/TikTok: เปิด 5 คลิปแรก อ่านคอมเมนต์ จดคำถามและสิ่งที่คนขอ
ผลลัพธ์: ตาราง คำที่พิมพ์ | autocomplete ที่ขึ้นจริง | บอกอะไร → กลุ่มความต้องการ → ไอเดียสินค้า 10 ข้อ + #1
ห้ามแต่ง autocomplete และห้ามอ้างว่าเป็นยอดค้นหา แยกข้อมูลจริงกับการวิเคราะห์
```

---

## B. Forums: Pantip (Thai) / Reddit (English)
1. Find 3–5 relevant rooms/subreddits (Pantip: ห้องศาลาประชาคม, ห้องไกลบ้าน, ห้องสีลม; or search tags).
2. Search pain words: `ช่วยด้วย`, `ทำยังไงดี`, `ไม่รู้จะเริ่มยังไง`, `โดนหลอก`, `เสียเวลา`, `ท้อ`, `มีใครเคย`; Reddit: "struggling", "how do I", "anyone else", "wish there was", "what worked".
3. Read **posts and comments** of the 20 most-replied threads. Comments often hold the real need.
4. Strong problem signals: repeated questions, people saying what they already tried and failed, people asking for a template/example/checklist, "I wish there was…", emotional language.
5. Note **who** is asking (age, situation, beginner vs. experienced): specific audiences beat broad ones.
6. Group into problem clusters (one underlying need, many phrasings).
7. Market gaps: what existing advice/products miss (too generic, too long, not for beginners, no worked examples, wrong format, nothing in Thai).

**Ready-to-run prompt:**
```
เปิด [Pantip/Reddit] ค้นคำว่า: [คำ 1], [คำ 2], [คำ 3]
อ่านทั้งกระทู้และคอมเมนต์ 20 กระทู้ที่คนตอบเยอะที่สุด
หา: (1) ปัญหาที่ถามซ้ำ (2) คำพูดที่คนใช้จริง (ยกมาตรง ๆ) (3) สิ่งที่ลองแล้วไม่ได้ผล (4) สิ่งที่อยากได้แต่ยังไม่มีใครทำ
ผลลัพธ์: ตาราง กระทู้ | ปัญหา | คำพูดจริง → กลุ่มปัญหา 5 กลุ่ม → ช่องว่างตลาด → ไอเดียเครื่องมือ 10 ข้อ เรียงตามหลักฐาน
ห้ามแต่งกระทู้หรือคำพูด
```

---

## C. Facebook Ad Library
1. facebook.com/ads/library · Country: Thailand (or target) · All ads · search niche keywords.
2. Focus on ads **active 30+ days** (likely profitable) and advertisers running **many variations** of one offer.
3. For each, record three layers:
   - **FACT**: copy, offer, price, format, CTA, landing type (Messenger / LINE / page) exactly as seen
   - **PATTERN**: what repeats across advertisers (promise, angle, price point, format)
   - **OPPORTUNITY**: what we can do cheaper, simpler, more specific, or for a neglected audience
4. Hunt **"advertised but overbuilt"**: a 2,000–10,000฿ course whose single most-wanted piece can be sold as a 99–299฿ tool.

**Ready-to-run prompt:**
```
เปิด facebook.com/ads/library ประเทศ: ไทย ค้นคำ: [คำ 1], [คำ 2], [คำ 3]
ดูแอดที่ยังรันอยู่และรันมานานกว่า 30 วัน
แต่ละแอดบันทึก FACT (ข้อความ/ราคา/ข้อเสนอที่เห็นจริง) → PATTERN (ที่ซ้ำกันหลายเจ้า) → OPPORTUNITY (ช่องที่เราทำได้ถูกกว่า ง่ายกว่า เจาะกว่า)
มองหาแอดที่ขายของใหญ่เกินไป แล้วเสนอชิ้นเล็กที่ขายได้ 99–299฿
ห้ามแต่งแอดหรือตัวเลข
```

---

## D. Competitor reviews → Hidden Demand Gap
Input: reviews/comments of a competing course, ebook, app or product (user pastes them, or read the Shopee/Lazada/Amazon/Etsy reviews page).
1. Split into: praised / complained about / asked for / who it doesn't fit.
2. 1–3★ reviews are the gold: each complaint is a spec for a better product.
3. Propose 3 products that answer the complaints directly (format, contents, price).

---

## E. Instagram / TikTok hook mining (feeds Mode 3)
1. Find 5–10 top creators in the niche; open their best-performing reels (well above their usual views).
2. For each strong reel record: spoken hook, on-screen hook, visual hook, opening concept. Quote accurately; skip what you can't see.
3. Reverse-engineer: hook type, audience, core desire/problem, curiosity gap, specificity, payoff.
4. Strip the niche details into reusable templates ("[Unexpected thing] completely changed how I [result]").
5. Cluster: the same mechanism working for several creators = a proven formula.
Never fabricate creators, reels, hooks or numbers.

---

## Combined research output
1. **Sources used** (platform, keywords, date) · what you could not access
2. **Evidence table** (ข้อมูลจริง): source | exact text | what it reveals
3. **Problem clusters** (การวิเคราะห์): theme · evidence · audience · problem/goal · what they want
4. **Market gaps:** what's missing in what already exists
5. **Words the audience uses:** exact phrases to reuse in hooks and ads
6. → hand off to Mode 2
