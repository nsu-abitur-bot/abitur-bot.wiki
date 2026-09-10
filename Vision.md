# Vision

## Project Topic and Description

A consultant for NSU applicants and first-year students, available in Telegram, MAX and on the web, with an administration panel for the people who maintain its content.

The bot answers questions about admission and about what happens right after it — enrolment paperwork, dormitory check-in, how classes are organised. It also lets an applicant track their position in the admission ranking lists. The administration panel is how the knowledge base, the FAQ, abbreviation expansions and answer policy are kept correct — by university staff, not only by the development team.

## What Problem Are We Solving?

Entering a university is a stressful stage, and the information an applicant needs is not in one place. That much was clear from the start. What we learned by working the admissions consultation phone line in summer 2026 is more specific, and it changes the problem statement.

**Roughly half of the questions people actually ask have no answer on the NSU website at all.** Not "hard to find" — absent. Where to go first when checking into the dormitory, what to bring from the military registration office, how to sign a tuition contract, whether there is someone in the study group to contact when you fall ill. This knowledge exists only in the heads of the staff who perform these procedures. No amount of improving search over the website will surface it; it has to be collected from people and written down.

The second finding: **passing scores are almost never the reason someone calls.** They are looked up on the website. What people ask instead is personal — "I have this many points, where do I get in?" That is a different question, and answering it requires computing against structured data rather than retrieving a document.

Third: tracking one's position in the ranking lists is a routine chore. The applicant opens the website several times a day, finds the page, enters their identifier and checks whether anything moved. It raises anxiety and adds nothing.

And for the people maintaining the product: keeping answers correct must not require a developer. Every correction that goes through a pull request is a correction that waits.

## What Scenario Is Proposed to Solve the Problem

### Answering a question

The answer is assembled in layers, cheapest first:

1. A curated exact answer from the FAQ, if the question is one of the frequent ones.
2. Retrieval over the knowledge base (RAG) for everything documented.
3. Generation by a language model with access to structured data through tools — for example, passing scores are read from the database, not invented.

If none of the layers has grounds for an answer, the bot says so and routes the person to a specific member of staff. An invented route is more dangerous than an invented fact, because nobody can check it against a document.

### Personal questions about chances

The bot has a structural advantage here over both the website and a human consultant: it can compare an applicant's score against previous years' passing scores across all programmes instantly. The conservative form of this feature shows the numbers and the gap without predicting the outcome. Where the wording is agreed with the admissions office, it may also state whether chances are high or low — always with the caveat that nothing is guaranteed, and with paid enrolment mentioned as a fallback.

### Tracking position in the ranking list

The applicant gives their identifier once and receives notifications when their position changes. No repeated visits to the website.

### Maintaining content

University staff — not only the development team — edit answers through the administration panel: drafts, approval, version history. Every record carries where it came from, who confirmed it and when, because admission rules change from year to year. Automatic extraction may fill empty records and propose changes for review, but never overwrites a record a human has confirmed.

## Answer Policy

Some questions require not a correct fact but a correct way of answering, and this is a product requirement rather than a matter of tone.

The admissions office asked explicitly that consultants **not recommend** which programme to choose — only describe how the options differ. The same restraint applies to the bot, more strictly: it speaks on behalf of the university, to thousands of people, verbatim, and its answer can be screenshotted and forwarded.

The principle we build on: **show data, describe options, explain mechanisms — but do not predict and do not choose for the person.** Anything outside what has been confirmed is an honest hand-off to a member of staff.

## What Is the Expected Result of the Project?

The previous year produced a working system that never reached a single real user. So the result is not stated as a list of features this time.

**The result is a product people use.** Concretely: it works publicly with live users well before the admission campaign, on topics that matter year-round; content is corrected by university staff without a release; answer quality is measured automatically on every change rather than reviewed by hand; and by the time the campaign starts, the system has been running for months instead of debuting.

## Key Features

1. Answering questions about admission and about the first weeks that follow, in Telegram, MAX and on the web.
2. Procedural knowledge that exists nowhere else in written form — collected from the staff who own each procedure.
3. Personal comparison of an applicant's scores against previous years' passing scores.
4. Notifications about changes in position in the ranking lists.
5. A content platform where university staff maintain answers themselves, with provenance and approval.
6. Automatic evaluation of answer quality, and guardrails that make the bot decline and route rather than improvise.
