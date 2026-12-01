# Prompt Pack for Summer Interns

Copy, paste, and replace the `[brackets]`. Every prompt follows the **5-line brief**: Role, Context, Task, Format, Checks.

> ⚠️ Use these only with data you're allowed to share with the tool. With company data, use your company's approved AI tool, or anonymise first.

---

## Power techniques (add these to any prompt)

| Technique | Add this line | When |
|---|---|---|
| **Ask me first** | "Before you start, ask me up to 5 questions that would improve your answer." | Vague or high-stakes tasks |
| **Code for numbers** | "Use code to calculate. Show the code and the result." | Any maths, counts, percentages |
| **Ground it** | "Cite a source link for every fact. If you can't find it, write 'not found'." | Any research |
| **Data check first** | "Before analysing, list data-quality issues and wait for my approval." | Any spreadsheet |
| **Few-shot** | "Here are 3 examples of how I want it done: …" | Classification, tone, formats |
| **Red team** | "Now act as a sceptical [CFO / customer / competitor]. List the 5 weakest points." | Before sending anything |
| **Assumptions** | "List every assumption you made, ranked by how much it changes the answer." | Estimates, models |
| **Two ways round** | Run comparisons twice with the options swapped. | Choosing between options |
| **Reverse prompt** | "Write the prompt that would have got me this output in one go." | Building your prompt library |
| **Step back** | "What question should I really be asking here?" | When you're stuck |

---

## Everyone (week 1)

**Get up to speed on a company or industry**
```
ROLE: You are an industry analyst briefing a new joiner.
CONTEXT: I start an internship in [function] at [company] in [industry] next week.
TASK: Give me (1) how this industry makes money, (2) the top 5 players and how
they differ, (3) 5 key metrics people in [function] track, with definitions,
(4) 10 terms or acronyms I'll hear in week 1, (5) 5 smart questions to ask my
manager.
FORMAT: Headed sections, tight bullets.
CHECKS: Cite sources for facts and numbers. Flag anything older than 2025.
```

**Understand my project brief**
```
Here's my internship project brief: [paste].
1. Restate the problem in one sentence. 2. Build an issue tree (MECE) of the
questions I need to answer. 3. For each branch: the data I'd need and where
I'd likely find it. 4. Five clarifying questions for my manager.
Ask me questions first if the brief is ambiguous.
```

**Turn notes into a status update**
```
Turn these rough notes into a weekly update for my manager: [paste].
Format: Done / In progress / Blocked (what I need, from whom) / Next week.
Under 150 words. Keep my numbers exactly as given; don't add any.
```

---

## Marketing & Brand

**Review mining (customer sentiment)**
```
ROLE: Consumer insights analyst.
CONTEXT: Attached are [N] reviews of [product] from [platforms].
TASK: Check for duplicates and spam first. Then classify each by theme
([list themes]) and sentiment (treat sarcasm as negative; some are in
Hinglish). Show theme share over time, and the top 3 drivers of 1-2 star
reviews with verbatim quotes.
CHECKS: Use code to count. Report how many reviews you excluded and why.
```

**Competitor content teardown**
```
Analyse the positioning of [Brand A, B, C] from their websites, Instagram
bios and recent campaigns. Table: target customer, core promise, proof
points, tone of voice, price cue, channels. Then: where is the white space?
Cite a link for every claim.
```

**Campaign variants (then test them!)**
```
Write 5 ad headline variants (under 40 characters each) for [product] aimed at
[audience], each using a different angle: price, health, taste, convenience,
social proof. Use code to count the characters and show the count.
```

## Sales & Business Development

**Account research before a call**
```
I have a call with [role] at [company] on [date]. From public sources: what
they do, recent news (last 6 months), likely priorities for someone in this
role, 3 pain points our [product] could address, and 5 discovery questions.
Cite links. Say "not found" rather than guess.
```

**Objection handling**
```
Act as a tough [procurement head] at [type of company]. I'm selling [product].
Raise objections one at a time and wait for my reply. After 5 rounds, score
my answers and tell me how to improve.
```

## Product Management

**Interview synthesis**
```
Attached are notes from [N] user interviews. Cluster the pain points (with the
number of users mentioning each), map them to Jobs-to-be-Done, and list 3
opportunities ranked by frequency × severity. Quote users verbatim. Separate
what users SAID from what you INFER.
```

**PRD first draft**
```
Draft a one-page PRD for [feature]: problem, target user, success metrics
(with how we'd measure them), user stories, scope / out of scope, risks, open
questions. Ask me 5 clarifying questions before you write.
```

**Clickable prototype** (in a vibe-coding tool such as Lovable, Bolt, v0, Claude or Gemini Canvas)
```
Build a clickable mobile prototype for [feature]: [3-5 screens described].
Use realistic dummy data. No login. Keep it simple and clean.
```

## Finance

**Formula helper**
```
In Excel, column A has dates, B has region, C has revenue. Write a formula for
[month-on-month growth by region]. Explain each part and give one test case I
can check by hand.
```

**Variance commentary**
```
Here's actual vs budget by line item: [paste]. Write variance commentary for
the top 5 variances by absolute size: what, likely drivers (labelled as
hypotheses), and questions to ask the business owner. Use code to compute the
variances. Don't do the maths in your head.
```

**Model sanity check**
```
Here are the assumptions of my model: [paste]. Act as a sceptical CFO: which
assumptions are aggressive versus industry benchmarks, which have the most
impact on the output, and what sensitivity tables should I add?
```

## Consulting, Strategy & Ops

**Hypothesis tree**
```
Problem: [e.g. "Why are East region sales down 70% in Sep?"]. Build a
hypothesis tree (MECE). For each hypothesis: the evidence that would prove or
disprove it, and the fastest way to get that evidence.
```

**Document Q&A** (NotebookLM, or your company's approved tool)
```
Using only the uploaded documents, answer: [question]. Cite the document and
page for every claim. If the documents don't answer it, say so.
```

**SOP draft**
```
Turn this process description into an SOP: purpose, scope, roles, numbered
steps, exceptions, and a checklist: [paste].
```

---

## Before you hit send: the final check prompt

```
Review the attached [deck/email/analysis] as my demanding manager would:
1. Any number that doesn't add up or isn't sourced?
2. Any claim that's stronger than the evidence?
3. Is the "so what" clear in the first 2 lines?
4. What question will I definitely be asked that this doesn't answer?
```
