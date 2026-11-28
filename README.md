🇫🇷 [Lire en français](README.fr.md)
# Sawti 360 — Trusted Dubbing

*Helping Tunisian works travel in derja, with ethical dubbing supervised by humans.*

Sawti 360 dubs a work from derja into French: a film, but also a YouTube video, a Short, or a podcast. AI proposes, the creator decides. Every voice has a Voice Passport: without consent, nothing is generated. At export, the work leaves with a 360° Passport that anyone can verify.

"AI proposes · Humans decide · Trust accompanies every export."

Hackathon IA Éthique 360, 5th edition (Junior Entreprise INSAT and OIF).

**What's new:** AI dubbing tools produce a voice. Sawti 360 produces a voice and the proof that it is legitimate, measured, and traceable.

## Table of Contents

- [The Problem](#the-problem)
- [The Solution](#the-solution)
- [Prototype Overview](#prototype-overview)
- [Progress Status](#progress-status)
- [The Film's 360° Passport](#the-films-360-passport)
- [Role of AI: built or reused](#role-of-ai-built-or-reused)
- [360° Ethical Approach](#360-ethical-approach)
- [Alignment with the Francophonie](#alignment-with-the-francophonie)
- [Business Model](#business-model)
- [Team](#team)
- [Intellectual Property](#intellectual-property)
- [Sources](#sources)

## The Problem

An independent Tunisian filmmaker faces a language barrier that keeps his films in derja from being understood when shown at festivals or to foreign audiences, resulting in award-winning but invisible films. The AI tools that could dub them carry another risk: cloned voices without consent, unlabeled content, no trace of who decided what.

**Side 1: the film doesn't travel.** Tunisian amateur filmmaker Mohamed Karim Dahmouni explained that subtitles help, but dubbing is what lets a film travel. Any use of his image or voice in the project is conditional on written agreement.

> "A film the audience doesn't understand remains invisible, even if it's extraordinary. Mine are in Tunisian dialect, and they stop at the language barrier. Subtitles help a little, but only dubbing lets a film travel."
> Mohamed Karim Dahmouni, Tunisian amateur filmmaker.

**Side 2: AI dubbing is a minefield.** AI Academy briefs cite real cases: in France, a deceased voice actor's voice recreated by AI for a trailer when his family had only agreed to a trial, followed by 25 voice actors obtaining the withdrawal of 47 models cloning their voices; AI-dubbed anime uploaded then taken down within days; a synthetic voice in a documentary with no on-screen disclosure. Technology alone isn't enough: consent, transparency, and accountability are required.

**Our approach.** This assessment draws on the interview with Mohamed Karim Dahmouni and on consent, transparency, and traceability issues documented in the industry. WER is the chosen metric for evaluating derja transcription; no numerical results are claimed in this README.

**Beyond cinema.** The same blocker affects online creators: a YouTube video, a Short, a podcast, or an AI-generated video in derja stays within the audience that understands derja. The journey and the trust layer are the same; only the declared use in the Voice Passport changes (`online_video_dubbing`: YouTube, Shorts, Reels, podcasts).

## The Solution

Sawti 360 is supervised dubbing wrapped in a trust layer. AI dubbing tools produce a voice. Sawti 360 produces a voice and the proof that it is legitimate, measured, and traceable.

### A film's journey: ten steps, ten trust gates

| #  | Step                         | What happens                                                                                | Trust gate |
| -- | ------------------------------ | ---------------------------------------------------------------------------------------------- | ------------------ |
| 1  | Local import                   | The filmmaker uploads a clip; nothing leaves their machine                                     | Security         |
| 2  | Track separation         | Dialogue separated from music and ambient sound                                               | Sustainability        |
| 3  | Transcription                  | Derja, French, and mixed, with a confidence score per segment                                   | Diversity         |
| 4  | Transcription validation | The filmmaker or a transcriber makes corrections                                                       | Human control   |
| 5  | Contextual translation        | Proposals with a cultural glossary, fidelity checker (numbers, names, negations) | Robustness         |
| 6  | Adaptation and validation       | The adapter accepts, rewrites, or rejects each line                                    | Accountability    |
| 7  | Voice selection               | Neutral or consented voice; the rules engine checks the Voice Passport                  | Consent       |
| 8  | Synthesis and mixing            | Voice generated using the smallest sufficient model                                           | Sustainability        |
| 9  | Labeling                    | Visible label, metadata, voice credits                                             | Transparency       |
| 10 | Export                         | Dubbed track, subtitles, and signed 360° Passport                                          | All gates  |


### The nine modules of the trust layer

| Principle                | Sawti 360 Module                       | What the module does                                                                                                                              |
| ----------------------- | --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Human control        | Validation and stop button          | Validation of every line; nothing ships without validation                                                                                      |
| Consent            | Voice Passport and rules engine | Consent registry (who, which use, for how long, what compensation, right of withdrawal); refusal of any generation outside the license |
| Equitable access       | Equitable access                      | Measurement of gaps across regional accents; free tier for students and small organizations                                                                   |
| Diversity              | Sawti-Bench                            | Testing in French, derja, Arabic, and Amazigh where data exists; publication of gaps, even unflattering ones                                                         |
| Transparency            | Label and voice credits          | Visible label, machine-readable C2PA-style manifest, credits, verification QR code                                                                        |
| Accountability         | Audit log and ethics officer | Hash-chained log, named ethics officer, appeals process                                                                                         |
| Robustness              | Guardrails and red team            | Blocking of unregistered voices and public figures, attack testing, report button                                                                   |
| Data security | Local vault                           | Local processing, encryption, role-based access, never sending an unreleased film to a public AI                                                                 |
| Sustainability             | Energy panel                       | kWh and gCO₂ per generation, eco mode using the smallest sufficient model                                                                      |


| What the AI does                                                                       | What it does not decide                                                 |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| It proposes a transcription                                                         | The user validates the final text                                 |
| It proposes a translation and flags discrepancies in numbers, names, negations | The user accepts, rewrites, or rejects each line               |
| It generates a voice if the rules engine allows it                              | The user sets the uses, the projects and the duration, and can revoke |
| It measures its own energy consumption                                                            | The ethics-responsible user validates the passport before export                 |

## Prototype Overview

Live prototype: **[sawti360.vercel.app](https://sawti360.vercel.app/)**. Screenshots of the current site, in demo mode: accounts, projects, and voices are fictional. Every element carries a **Real**, **Simulated**, or **Example** label.

### 1. Home

"Trusted dubbing": every voice has a passport, every work leaves with its 360° Passport.

![Home](docs/prototype/00-accueil.png)

### 2. Creator Dashboard

An overview of the creator's projects and access to every step of the journey.

![Dashboard](docs/prototype/01-tableau-de-bord.png)

### 3. Line-by-line validated translation

LLM 1 translates, LLM 2 reviews, the fidelity checker flags a number that changed (300 dinars became 30). Nothing is generated without the creator's approval.

![Translation](docs/prototype/02-traduction.png)

### 4. Voice authorizations

To keep an original voice, you indicate whether the person is alive (consent via a secure link) or deceased (authorization signed by the family). As long as the agreement is missing, the voice stays blocked.

![Authorizations](docs/prototype/03-autorisations.png)

### 5. Generation

All conditions must be met before launching synthesis: characters confirmed, voices authorized, translation approved, sufficient credits.

![Generation](docs/prototype/04-generation.png)

### 6. 360° Passport

The work's signed record, verified in the browser, exportable as a PDF, with its public-access QR code.

![360° Passport](docs/prototype/05-passeport-360.png)

### 7. Trust Center: audit log

Every decision is recorded in a chained log; "Simulate tampering" shows that a modified line breaks everything after it.

![Audit log](docs/prototype/06-journal-audit.png)

### 8. Voice Library

Voices licensed for lending: sample, languages, per-project rate, and status (available, license revoked).

![Voice library](docs/prototype/07-bibliotheque.png)

### 9. Public Verification

Anyone can verify a 360° Passport, with no account needed: just upload the PDF exported from Sawti 360. The PDF contains the signed passport; its signature is recalculated in the browser, without sending anything.

![Public verification](docs/prototype/08-verifier.png)

### 10. Business Model Canvas

Trust at the center of the model: the offer, stakeholders, money, and trust, block by block.

![Business Model Canvas](docs/prototype/09-business-model-canvas.png)

**Real today:** in-browser audio extraction, line segmentation (Whisper via Groq), derja transcription, speaker identification and translation (Gemini), review by a second LLM and fidelity checker, French voices (ElevenLabs) after the rules engine, consent via email, signed 360° Passport and public verification, chained audit log, MP4 export with AI label and QR code.

**Still simulated:** lip-sync and mixing, payments, per-generation energy measurement, voice verification via paragraph reading (in development).

## The Film's 360° Passport

At every export, Sawti 360 generates a record that is human-readable and machine-verifiable. A festival, producer, or funder can check it with a QR code, without having to take our word for it.

| Section        | Content                                                                                                                             |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Identity       | Title, version, date, hash of the exported film                                                                                         |
| Voice            | For each voice: human, consented, or neutral; license ID; authorized uses; duration; status (valid or revoked) |
| Languages         | Quality scores per language and per tested accent; gaps published                                                                               |
| Transparency    | Label, provenance manifest, mention of AI-generated passages                                                                            |
| Accountability | Ethics officer, validator, audit-log head hash, number of generation refusals                             |
| Security      | Versions and fingerprints of the models used, local processing confirmed                                                           |
| Sustainability     | kWh and gCO₂ for the film, models compared                                                                                       |
| Signature       | Digital signature and verification QR code                                                                                         |

## Role of AI: built or reused

| Component                        | Reused or built                                                   | Planned evaluation                                |
| -------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------- |
| Derja and French transcription | Reused as a base; light adaptation if data allows | WER before and after, per language, on Sawti-Bench   |
| Contextual translation          | Reused, plus a glossary built with translators              | Qualitative evaluation by bilingual readers |
| Fidelity checker      | Built: rules, entities, back-translation                           | Precision and recall on 100 injected errors    |
| Consent engine           | Built: signed licenses and rules                                   | Attack testing, expected refusals                    |
| Clone detection (Shield)     | To be built on pre-trained voice embeddings                 | Error rate on test clones, published          |
| Voice                             | Reused (license verified), neutral or consented voice                 | Listening evaluation of quality and naturalness |
| Watermark and manifest           | Open-source watermark reused; manifest built                    | Robustness after compression and noise             |
| Energy panel                 | CodeCarbon reused                                                     | kWh and gCO₂ per minute of film                    |

Each model's and dataset's license is checked before use. AI is at the core of the solution, but humans keep the decision at every step.

## 360° Ethical Approach

Each principle of the program becomes a concrete, testable, and visible feature in the product.

| Principle                | Cases and references                                                                                                   | Sawti 360 Module                       |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| Consent            | Voice actor recreated by AI                                                                                                | Voice Passport and rules engine |
| Diversity              | Common Voice and Kabyle; 2005 UNESCO Convention; AI Act art. 10                                                    | Sawti-Bench                            |
| Transparency            | Synthetic voice in a documentary with no disclosure (2021); AI Act art. 50(4) and 50(2)                                   | Label and voice credits          |
| Accountability         | AI-dubbed anime taken down (2025); AI Act art. 26; ISO/IEC 42001                                                     | Audit log and ethics officer |
| Robustness              | Fake ad featuring an actor (2023); AI Act art. 15                                                               | Guardrails and red team            |
| Data security | 1.1 TB leak via a fake AI tool (2024); GDPR art. 32 and 33; law 2004-63                                         | Local vault                           |
| Sustainability             | A 5-second AI video ≈ 3.4 MJ (MIT Technology Review, 2025); UNESCO 2021; AI Act Annex XI                          | Energy panel                       |

### The six angles of the brief

| Angle               | Where it's addressed                                        | Residual risk and mitigation                                                           |
| ------------------- | -------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Creators      | Human validation, credit, voice credits        | Validation out of habit: targeted alerts and measured detection rate                 |
| Rights          | Voice Passport, model and data licenses | A voice already published cannot be withdrawn: the record states this clearly      |
| Data        | Local vault, datasheet, documented test set          | Small test set: limitations published                                                    |
| Cultures and languages | Sawti-Bench, cultural glossary, derja front and center   | Untranslatable expressions flagged for a human choice                               |
| Transparency     | Label, manifest, credits, QR code                        | A watermark can be removed: the manifest and label remain the proof             |
| The planet         | Energy panel, smallest sufficient model           | Voice models are the most costly: only one synthesis per validated line |

### Acknowledged limitations

- The project draws on the cited texts without claiming to constitute legal certification.
- Clone detection is not infallible.
- The scope depends on team size.

## Alignment with the Francophonie

- **Cultural and linguistic diversity**: the project starts from derja, a low-resource language, and moves toward French. We measure quality language by language so the gap is visible. Arabic is planned for the final round, followed by Amazigh, English, and Spanish, so creators can reach other audiences in their own voice.
- **Youth and entrepreneurship**: usage-based compensation for voice actors and planned free access for students and associations.
- **Inclusion and equality**: the tool targets young creators (filmmakers, video makers, podcasters) and small organizations without access to a dubbing studio. Export includes subtitles, useful for deaf and hard-of-hearing audiences.
- **Digital technology in service of people**: consent, rights holders' rights, and the filmmaker's freedom come before generation: the rules engine refuses by default.

## Business Model


| Block                  | Content                                                                                                                                                            |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Segments              | Independent filmmakers and producers, festivals, film clubs, local channels, platforms, voice actors                                                             |
| Value proposition | Help a derja film travel with human control and a 360° Passport that festivals and funders can verify; voice protection for actors |
| Channels                | Festivals, film schools, INSAT network, Francophone networks, online community                                                                                          |
| Customer relationship      | Onboarding support, shared glossary, built-in feedback                                                                                 |
| Revenue               | Subscription or per-minute-of-film payment; festival package; free tier for students and associations; usage-based compensation paid back to voices        |
| Key resources      | Derja-adapted models, Sawti-Bench, glossaries, registry of consented voices, product and ML team                                                            |
| Key activities      | Development, annotation, evaluation, attack testing, partnerships                                                                                             |
| Partners           | Adapters, translators, voice actors, festivals, studios, OIF, educational institutions                                                                      |
| Costs                | Compute, compensation for human validators, licenses, secure hosting                                                                                 |

## Team

| Role                                 | Responsibilities                                                                  | Member  |
| ------------------------------------- | --------------------------------------------------------------------------------- | ------- |
| Team lead and ethics officer | Field interviews, planning, deliverables, audit log, ethical decisions | Ahmed   |
| Speech AI                             | Derja transcription, Sawti-Bench, WER measurement                                   | Youssef |
| Language AI                             | Translation, glossary, fidelity checker                                | Koussay |
| Backend and security                | Voice Passport, rules engine, log, local vault, manifest            | Amine   |
| Frontend, audio, and communication     | Console, energy panel, voices and mixing, slides, video, README                 | Ghayth  |

## Intellectual Property

The team retains ownership of the project's intellectual property. It warrants that its contributions are original and comply with copyright, image and voice rights, and the licenses of the data and AI models used. No person's voice or image is used without written consent. OIF has a first-look right over prototypes and deliverables, as specified in the brief.

## Sources

- AI Academy / Novation AI Center of Excellence briefs: consent, diversity, transparency, accountability, robustness, data security, and sustainability. Reference texts: GDPR art. 9, 32, and 33; AI Act art. 10, 15, 26, 50, and Annex XI; ISO/IEC 42001; UNESCO 2005 and 2021.
- Interview with Mohamed Karim Dahmouni, filmmaker.
