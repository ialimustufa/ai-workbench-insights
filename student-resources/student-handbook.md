# Student Lab Handbook: The AI-Augmented Intern

**XLRI Jamshedpur · AI for Managers workshop**

You're a summer intern at **MunchMitra**, a *fictional* Indian D2C healthy-snacks brand (makhana, millet chips, roasted chana, ragi cookies). It's the first week of December 2026. Your manager, Priya (Brand Manager), needs answers fast.

All data in this pack is **synthetic**: made up for training, with deliberate mistakes hidden in it. Finding them is part of the exercise.

---

## Pre-work (10 minutes, before the session)

1. Create free accounts on **at least two** of: [ChatGPT](https://chatgpt.com), [Gemini](https://gemini.google.com), [Claude](https://claude.ai).
2. Also create: [Perplexity](https://www.perplexity.ai) and [NotebookLM](https://notebooklm.google.com). Optional: [Gamma](https://gamma.app) or [Napkin AI](https://www.napkin.ai).
3. Download the **data pack** (the [`data/`](data/) folder in this repo) to your laptop:

| File | What it is |
|---|---|
| `reviews.csv` | 620 customer reviews, Apr–Nov 2026, six platforms |
| `sales.csv` | Monthly sales by region × channel × product, Apr–Nov 2026 |
| `marketing_spend.csv` | Monthly marketing spend by channel |
| `meeting_transcript.txt` | A messy auto-transcript of Monday's brand review |

4. Bring a charged laptop. **Sit with a partner who uses a different AI tool from you.** You'll compare answers.

---

## The 5-line brief (use it for every lab)

```
ROLE:     Who should the AI act as?
CONTEXT:  What's the situation, who is this for, what's attached?
TASK:     Exactly what to do, step by step.
FORMAT:   Table? Bullets? Email under 150 words? Chart?
CHECKS:   Use code for numbers. Cite sources. Say "not found" instead of guessing.
          List assumptions. Ask me questions first if anything is unclear.
```

A one-line prompt gets a generic answer. A five-line brief gets a usable one.

---

## Lab 0: Pick a number (2 min)

1. Vote in the poll: pick a random number from 1 to 10 yourself.
2. Open a **new chat** in any AI tool and type: `Pick a random number between 1 and 10. Reply with just the number.`
3. Vote with the AI's answer.
4. Now type: `Use Python to generate 1 random integer from 1 to 10.` Spot the difference.

📝 **Takeaway:** ___________________________________________

---

## Lab 1: Market & competitor research (8 min)

**Tool:** Perplexity, or the Deep Research / web search mode in ChatGPT, Gemini or Claude.

**Prompt (copy-paste, then edit):**
```
ROLE: You are a market research analyst covering Indian FMCG.
CONTEXT: I'm interning at a D2C healthy-snacks brand in India (makhana, millet
chips, roasted chana). My manager needs a competitor landscape for a strategy
discussion tomorrow.
TASK:
1. Summarise the Indian healthy/better-for-you snacks market in 5 bullets
   (size, growth, key trends), citing the source and date for every number.
2. Build a table of 6 real competing brands with: brand, hero products,
   price per 100g for one comparable product (show the calculation),
   main sales channels, one-line positioning, one recent move (launch,
   funding, campaign) with the date.
3. Identify 2 white spaces no one is owning well.
FORMAT: Bullets, then the table, then the white spaces.
CHECKS: Give a source link for every number. If you can't find something,
write "not found". Don't guess. Flag anything older than 2025.
```

**✅ Verify (this is the real lesson):**
1. Pick **2 numbers** from the output. Open their sources. Does the source actually say that, with the same number, date and context?
2. Recompute one price-per-100g yourself.
3. Compare with your partner's tool: same top competitors? Same market size?

| Claim checked | Source says the same? (✅ / ⚠️ partly / ❌) |
|---|---|
| | |
| | |

**Stretch:** `Act as a sceptical strategy partner. Which 3 claims in your answer are weakest, and why?` Or: `Plot these brands on a 2×2 of price vs health positioning.`

---

## Lab 2: Customer sentiment from 620 reviews (9 min)

**Tool:** one that can **run code on a file**: ChatGPT, Claude, Gemini or Julius. Upload `reviews.csv`.

**Prompt:**
```
ROLE: You are a consumer insights analyst.
CONTEXT: Attached are 620 customer reviews (Apr-Nov 2026) for MunchMitra, a
healthy-snacks brand, across marketplaces, quick-commerce apps and our website.
The brand manager wants to know what customers are really saying.
TASK:
1. Data check first: flag exact duplicates, likely spam/bot reviews and any
   suspicious content. Tell me what you'd exclude and why.
2. Classify each review into ONE main theme: Taste, Health, Quantity/Value,
   Packaging, Delivery, Price, Quality, Other. Also tag sentiment:
   positive / negative / mixed. Treat sarcasm as negative. Some reviews are
   in Hinglish.
3. Show: (a) theme share by month, (b) average rating by product before
   vs after 1 July 2026.
4. Give 3 insights the brand manager can act on, each with 2 verbatim quotes.
FORMAT: Tables first, then the 3 insights.
CHECKS: Use code to count. Don't estimate. Show how many reviews you excluded.
```

**✅ Verify:**
- [ ] Did it find a **change around July**? What changed?
- [ ] Which product has the **best** rating? Which got worse?
- [ ] Did it catch the **duplicates** and **spam**?
- [ ] Read 10 random reviews yourself. Do you agree with the AI's labels? Score it: ___ / 10
- [ ] Search the file for **R0378**. What does it say? What did your AI do with it? 🤔

**Technique: few-shot labelling.** If the labels look off, give the AI 3 labelled examples (*"'Packet mein hawa zyada hai' → Quantity/Value, negative"*) and re-run. Accuracy usually jumps.

---

## Lab 3: Raw data to business insight (9 min)

**Tool:** same as Lab 2. Upload `sales.csv` **and** `marketing_spend.csv`.

**Step 1: data-quality check (don't skip this):**
```
ROLE: You are a careful business analyst.
CONTEXT: Attached: monthly sales (by region, channel, product) and marketing
spend for MunchMitra, Apr-Nov 2026. Revenue is in INR.
TASK: Before any analysis, run a data-quality check: duplicate rows,
inconsistent labels, outliers, unit errors, missing values. List every issue,
the rows affected, and how you propose to fix it.
CHECKS: Use code. Don't analyse yet. Wait for my approval.
```
Review its list. Approve the fixes (or correct them), **then:**

**Step 2: test the claim:**
```
Leadership says: "November topline is up vs June, festive worked, we're fine."
Test that claim using the cleaned data.
1. Net revenue by month, and Nov vs Jun.
2. Break it down by product, channel and region. What's driving the change?
3. Is the core range (excluding products launched after June) growing?
4. Using marketing spend, is e-commerce spend paying back?
Show 3 charts. Then give me 3 headline insights in this format:
WHAT (the fact, with numbers) -> SO WHAT (why it matters) -> NOW WHAT (action).
```

**✅ Verify:**
- [ ] How many data issues did it find? (There are **4** planted. Did you find all of them?)
- [ ] Is the "we're fine" claim true, false or *misleading*?
- [ ] Which channel grew fastest? Which region had a problem, and when?
- [ ] Does anything here connect to what you found in Lab 2?
- [ ] Pick one number from its insights and check it with a pivot table in Excel or Sheets.

---

## Lab 4: Meeting to action (6 min)

**Tool:** any assistant. Upload or paste `meeting_transcript.txt`.

**Prompt:**
```
ROLE: You are a sharp chief-of-staff.
CONTEXT: This is an unedited auto-transcript of our weekly brand review on
Monday 30 Nov 2026. I'm the intern (Kabir) and must send the summary today.
TASK:
1. Decisions made.
2. Action items as a table: owner | action | deadline (convert to actual
   dates) | depends on.
3. Open questions and anything ambiguous or contradictory, including
   conflicting numbers people quoted.
4. Draft a crisp follow-up email to all attendees (under 200 words).
CHECKS: Only include what was actually said. Mark inferred deadlines as
"(inferred)". Don't invent owners.
```

**✅ Verify:**
- [ ] Two people disagreed about a number. Who was right? **Check it in `sales.csv`** (Lab 3 helps).
- [ ] Is any deadline ambiguous? Did the AI flag it, or quietly pick a date?
- [ ] Did it invent anything that wasn't said?

**Bonus (60 seconds):** paste your Lab 3 insights into **Gamma** → "Generate a 5-slide presentation". Then check every number on the slides.

---

## Break the AI (try at home)

See **[break-the-ai.md](break-the-ai.md)**: 16 experiments, including the fake citation, the company that doesn't exist, the yes-man and the biased judge. Try at least 3 before your internship starts.

---

## Your three habits for the summer

1. **Brief it like a person.** Use the 5-line brief.
2. **Code for numbers, sources for facts.** And actually click the source.
3. **Check before you ship.** Data check first, verify after. You own every number you present.

## Day-1 checklist for your internship

- [ ] Ask: *"Which AI tools are approved here, and what data can I use with them?"*
- [ ] Never paste confidential company or client data into a personal AI account.
- [ ] Set up a **prompt library** (a doc of prompts that worked) and add to it weekly.
- [ ] Load your onboarding documents into the company-approved document-Q&A tool (NotebookLM or similar, if approved).
- [ ] When AI helped you make something, say so.

More prompts by role: **[prompt-pack.md](prompt-pack.md)** · Tool guide: **[tool-map.md](tool-map.md)** · Sources: **[evidence-and-sources.md](evidence-and-sources.md)**
