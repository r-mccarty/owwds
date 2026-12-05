# Organizing information and writing FAQs

How OpticWorks pages, docs and support content are ordered and grouped. This is part of the
OpticWorks web design system (owwds). It applies to the website (optic.works), product and
support pages, and customer-facing documents.

**Source.** The ordering rules follow the US federal plain language guidelines, "Organize the
information" (<https://digital.gov/guides/plain-language/principles/organize>). That page doesn't
cover FAQs, heading styles or paragraph length. The rules for those, in [FAQs](#faqs) and
[Headings](#headings), are OpticWorks's own and are marked as such.

## 1. Start from the reader's questions

Before writing, answer the questions the guideline asks:

- Who is the audience?
- What do they already know about the subject?
- What do they need to know?
- What questions will they have?
- What is the best outcome for them, and for OpticWorks?

The guideline puts it this way: people read to "get answers quickly", to learn "how to do something
or what happens if they don't do something". Write down the reader's top three questions before
drafting. If the page doesn't answer them near the top, it's in the wrong order.

## 2. Most important first

From the guideline: "Start by stating your purpose and the bottom line." Then:

- **Put the most important information at the beginning.** The first sentence of a page or section
  says what it is for, or what the reader must do.
- **Put background toward the end**, and only when it's needed.
- **Put general before special.** Information that applies to most readers in most situations comes
  first. Specialised cases come later.
- **Put steps in the order they happen.** A process is written as numbered steps in the order the
  customer (and OpticWorks) will follow them: order, ship, install, support.

Examples:

| Page | First thing the reader sees |
|---|---|
| Product page | What it is and who it's for, then its claim status |
| Support page | How to get help now (the ticket form, support@optic.works), then self-help |
| Returns or warranty | What's covered and the first step to start a claim. The legal wording comes after, unchanged (legal pages need owner approval) |
| Changelog entry | What changed for the customer, then details |

## 3. Group related information

- Group by **what the reader is trying to do**, not by how OpticWorks is organised internally. Group
  by "Buying", "Using", "Getting help", not by "Sales", "Engineering", "Support".
- One topic per section. When a section answers two different questions, split it.
- Long or complex pages get a table of contents or links to their subheads, as the guideline asks for
  "lengthy and complex documents". The TOC must be a reliable roadmap: every entry is a real heading
  on the page, in the same order.

## Headings

*OpticWorks rule; the guideline doesn't classify headings.*

| Style | Use for | Example |
|---|---|---|
| Question | Support, FAQ and help content, where the reader arrives with a question | "How do I track my order?" |
| Statement | Instructions and policies, where the heading can carry the answer | "Orders ship within the US only" |
| Topic | Navigation and reference pages with many short sections | "Specifications", "Downloads" |

- A heading is specific enough that scanning the headings alone answers "is this page for me?"
- Don't skip heading levels: `h1` once per page, then `h2`, `h3`. This also serves the WCAG 2.1 work
  (#1): headings must describe their section (SC 2.4.6).

## FAQs

*OpticWorks rule; the guideline doesn't mention FAQs.*

An FAQ is a **fallback, not a structure**. If a question is frequent, its answer belongs on the
page where the reader meets the problem. Write it there first, under a question heading. Keep an
FAQ section only when it meets all of these:

1. **Real questions.** Every entry is a question customers or support actually asked (support
   tickets, contact-form messages). Don't invent questions to fit marketing points.
2. **Short answers.** The answer comes first: "Yes, …", "No, …", or the direct step. Detail follows
   in a sentence or two, and a link goes to the page that owns the topic.
3. **Grouped and ordered.** Group under topic headings ("Orders", "Shipping", "Accounts", "Product").
   Within a group, put the most-asked question first. With more than about ten entries, add the
   group TOC.
4. **One home per answer.** An answer that also appears on a product or policy page links there
   instead of restating it, so the two can't drift. Legal, warranty and returns answers always
   link to the approved page.
5. **Honest claims.** The same claim rules as product copy apply. Label capability claims with their
   status, and never state shipping times, prices or test results that the store or owner hasn't
   approved.
6. **Reviewed.** Remove or rewrite an entry when the product or policy changes. Each FAQ page lists
   its owner and last review date.

## Checklist

- [ ] The first sentence says what the page is for, or what to do.
- [ ] The reader's top three questions are answered near the top.
- [ ] Steps are numbered and in the order they happen.
- [ ] General information comes before special cases, and background comes last.
- [ ] Every section answers one question, and its heading says which.
- [ ] Long pages have an accurate TOC.
- [ ] An FAQ exists only for real, repeated questions. Its answers lead with the answer and link to the owning page.
