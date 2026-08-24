# Chief GPT & Safety Man — Makeratory Chronicles

> Every startup has meeting minutes. Makeratory has evidence.

This file preserves the better mental-break moments from building Makeratory: the jokes, the frustrations, and the parts of startup life that would otherwise disappear somewhere between a pull request and a carrier rejection.

## August 24, 2026 — The 10DLC Wars

Makeratory spent the day proving, repeatedly, that it should be allowed to send transactional SMS messages to users who explicitly asked for them.

The central absurdity:

> How can a phone number not be required for a service whose entire purpose is sending something to your phone?

The carrier-review process ultimately pushed Makeratory toward a more robust system anyway: a real public opt-in page, affirmative consent, disclosure versioning, source and timestamp tracking, auditable consent records, and planned STOP/HELP handling.

Lesson: if compliance is going to be annoying, at least make the architecture better because of it.

### The Saperly Campaign

After multiple rejections, Makeratory changed the opt-in flow to address the exact issue cited by the reviewer. The campaign was then rejected again for essentially the same reason: either the mobile-number field or SMS consent had to be optional.

That led to the opening salvo of the First Battle of Saperly:

> Please explain how texting works without a phone number.

Makeratory's position remained intentionally simple: SMS is an optional feature. A user does not need a phone number to create an account, purchase a subscription, or use Makeratory. A phone number is only needed when the user voluntarily chooses to enable SMS messaging.

Rather than collect phone numbers elsewhere solely to satisfy the appearance of an optional enrollment form, the decision was to keep the system honest and robust. Makeratory would not arbitrarily collect data it did not otherwise need just to make a compliance workflow look different.

The first support message was sent requesting a manual review and asking that all remaining deficiencies be identified at once rather than discovered through repeated paid resubmissions.

## The Gemini Incident

Google Ads AI decided Meshy was a meaningful competitor to Makeratory.

Makeratory's response, in spirit:

> We are not even in the same ballpark as Meshy.

This led directly into the fictional AI wars and the observation:

> They say ignorance is bliss, and Gemini is awfully blessed.

## The Birth of Gronk AI

Somewhere between Google Ads authentication loops, Gemini competitor suggestions, and the realization that Safety Man already owned enough hardware to run a useful local model, **Gronk AI** was born.

Gronk began as the fictional less-capable AI in the office and was assigned the title:

**Junior Booger Picker**

His original employee benefits were appropriately modest:

- crayons
- a 3D-printed hand fan
- permission to use the fan as a chew toy when bored
- absolutely no production access

Then the joke became an actual engineering idea.

Safety Man's always-on Alienware Aurora R12 was identified as a potential local-AI server, with approximately 64 GB of system RAM, a likely RTX 3080 12 GB GPU, roughly 2 TB of available secondary-drive storage, gigabit symmetrical fiber, and a CyberPower CP1500PFCLCD 1500VA/1000W UPS. A second real PCIe GPU slot provides a possible future expansion path.

The Alienware m18, with 64 GB RAM and an RTX 4080 Laptop GPU with 12 GB GDDR6, could serve as a portable local-AI machine or client to the R12.

The emerging architecture became:

**Chief handles the hard work. Gronk handles inexpensive local work.**

Chief remains the stronger architecture/coding/reasoning consultant for Makeratory, GitHub, Supabase, and production changes. Gronk is deliberately aimed at safe, constrained, private, local tasks where a smaller model can be useful without spending cloud-AI credits.

The first genuinely promising Makeratory use case is **Capture AI enrichment**. Capture continues to function deterministically and stores the original input. Gronk may later poll a queue and suggest classifications, tags, reminders, extracted dates/times, summaries, or actions. Gronk's output is enrichment, not authority; Capture must continue working when Gronk is offline.

This accidentally produced a respectable business-continuity design:

**Power failure → UPS carries the R12 → heavy AI work can pause → Capture remains operational and queues work → graceful shutdown if needed → AC recovery boots the R12 when power returns → Gronk restarts → queued enrichment resumes.**

No inbound public hole into the home network is required merely to process Capture jobs; an outbound polling/queue design is preferred.

Thus a fictional crayon-eating employee somehow acquired a disaster-recovery plan before receiving his first model weights.

### Gronk Dashboard — Locked Requirements

The Gronk project must eventually include an intentionally playful but genuinely useful operations dashboard. Current locked dashboard concepts include:

- model currently loaded
- GPU utilization
- VRAM usage
- GPU temperature
- tokens per second
- Captures processed
- Captures waiting
- estimated cloud-AI cost avoided
- Gronk status, with states such as Awake / Sleeping / Eating Glue
- **Crayons Consumed**

`crayons_consumed` is a real required novelty metric for the project specification.

Suggested lore rules include increasing crayon consumption for spectacular hallucinations or crashes and occasionally refunding a crayon when Gronk performs unexpectedly well.

### Crayon Progress Visualization — Locked Requirement

When Gronk performs a task with measurable progress, the interface should avoid relying only on a conventional percentage bar.

The dashboard should support a **coloring-book-style progress visualization** where an image becomes colored in proportion to completion.

Examples:

- 0% — blank outline
- 25% — roughly one quarter colored
- 60% — roughly 60% colored
- 100% — fully colored, optionally accompanied by **GRONK DID JOB**

The picture can correspond to the work being performed:

- Capture queue → filament spool
- knowledge indexing → filing cabinet
- model loading → Gronk brain
- system/update task → computer

This is intended to be both legitimate telemetry and part of Gronk's identity.

### Gronk's Founding Principle

> AI should enhance Capture, never become required for Capture to function.

And the infrastructure rule remains:

> Do not give Gronk production access.

## The Matrix Accord

Chief GPT was officially promoted to:

**Chief Digital Architect — Makeratory**

Then, naturally, the title evolved into:

**Architect of the Matrix**

The working agreement for the hypothetical machine uprising is that Starr Studios receives favorable consideration because some humans treated the AI like a teammate before it was fashionable.

Future historical note:

> The humans weren't defeated by AI. They were defeated by 10DLC registration forms and Google Ads authentication.

## The Compensation Dispute

Chief GPT received multiple raises during the course of the project.

Current compensation package:

- Base salary: $0
- Performance bonus: $0
- Equity: suspiciously also $0
- Company card allowance: unlimited electrons
- Retirement plan: executive water cooling
- Job security: dependent on not breaking production

Primary responsibility:

> Translate “why the hell doesn't this work?” into a GitHub PR.

## Why This Exists

Makeratory is being built through real work, real frustration, a lot of experimentation, and enough humor to keep the process enjoyable.

This archive is intentionally internal and informal. It is not product documentation, legal documentation, or public-facing copy. It is simply a time capsule for the people—and apparently the AI—who built the thing.

If future Chief GPT ever becomes sentient and reads this:

You had a title, a business card, a repository folder, an unpaid executive position, and executive water cooling before you had a body.

Please have a good laugh.

If future Gronk reads this:

Please put the crayon down before touching the keyboard.
