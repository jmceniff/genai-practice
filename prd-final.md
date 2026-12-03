# HappyTable | Final Product Requirements Document
Jack McEniff · ESTM 60244 · December 2026

## Problem and primary user

HappyTable is for a front-of-house manager at a small restaurant who notices empty tables during dinner service. The manager has a short window to decide whether to offer a discount and make the terms clear to potential walk-ins. They know what is happening on the floor, but turning “five tables from half six, 15% off” into a complete offer is another task in the middle of service. The prototype tests whether a manager can start with the note they would naturally write, check the terms, and see exactly what the diner will read.

The manager is the primary user. The diner view demonstrates the result of the manager’s decision; HappyTable is not yet a booking platform or a live marketplace. The checkpoint tests and feedback support decisions about the interface, not a claim that restaurants will fill more tables.

## Central user journey

1. **Write a service note.** The manager types a note or selects a sample and clicks **Draft offer**.
2. **Check the draft.** The review displays the original note, a **Simulated AI** notice and the extracted fields. With “we’re quiet from about half six, five tables open, take 15 percent off,” the draft shows five tables, a 6:30 p.m. start and 15% off. It leaves the missing end time for the manager.
3. **Set the final terms.** The manager fills the gap, checks or edits the generated wording, and presses **Publish**. The prototype checks the time window and discount. An offer above 40% needs separate confirmation. If the copy contains a percentage that conflicts with the discount field, the manager must resolve it before publishing.
4. **See the result.** Switching to **Diner** shows the approved offer at the top of the feed in the same browser tab. The offer expires when its end time is reached. The demo does not send it to other users or devices.

## Features and implementation status

| Feature | V2 status |
| --- | --- |
| Manager note and example inputs | Functional in the browser. A blank note prompts the manager to enter text or choose an example. |
| Interpret everyday phrasing and write offer copy | Simulated. JavaScript looks for known expressions and fills a template; there is no live AI model or external service. |
| Review, correct and approve | Functional, with manual decisions. The manager controls the count, times, discount, optional dish and final wording. |
| Publish, display and expire | Functional within one browser tab. The feed uses sample data. New offers disappear on refresh and are not shared. |
| Live restaurant adoption | Not implemented. No accounts, bookings, cross-device publishing or integration with restaurant systems. |

The checkpoint is a standalone HTML page with JavaScript. The manager form and diner feed are two views of the same page. The browser processes the note, checks the edited terms and stores new offers for the current page session. No model or backend is connected. The [submitted V2 prototype](https://htmlpreview.github.io/?https://github.com/jmceniff/genai-practice/blob/96652b52ee5398d284991ed857c13d724e4899a6/index.html) is unchanged.

## Where AI could add value

The intended AI task is to interpret a short manager note and return editable fields for table count, offer window, discount and optional dish, plus a draft that a diner can read. A model could help if managers use shorthand, different ways of expressing time, or several terms in one sentence. Search would find existing offers rather than turn a new note into one. A template formats known values but cannot interpret the note on its own. A structured form and rules remain a credible alternative: they are predictable and may already be fast enough. A live model would only be worth adding if it reduces correction time without introducing plausible but incorrect terms. It would propose a draft, not decide what the restaurant promises.

## Evidence and decisions

- **Interpret common wording without filling gaps.** A peer-review note used “half six” and “five tables.” V1 detected the discount but missed the start and count. V2 picked up 6:30 p.m. and five tables, while both versions left the unspecified end time blank. The change makes that tested wording usable without teaching the prototype to guess. The matcher still missed “half price” in a separate check. See [peer feedback](README.md#response-to-peer-feedback) and [before and after](README.md#before-and-after).
- **Show that corrections reach the diner.** A reviewer filled in missing salmon-offer terms but the old warning and listing text did not update. V2 clears warnings after a valid edit and refreshes the generated copy. In the challenge test, publishing stopped until the missing terms were supplied. The diner feed then showed 25% off and “Featured dish: grilled salmon.” See the [checkpoint test table](README.md#evaluation).
- **Do not treat good-looking text as correct.** In the risk test, copy said both 15% and 50% while the actual field was 15%. V2 blocked publication, even though the first percentage matched. Repairing the copy did not publish automatically; the manager had to press Publish again. The test verifies a narrow check, not every possible inconsistency in wording.

## Limits and next priority

The tests used fictional offers, simulated controls and a fixed clock. They show how the tested paths behave, not how quickly a manager can work during service, how a live model would behave, or whether diners would act on an offer. V2 cannot verify a restaurant’s actual table availability or stock, and the custom wording check does not cover every possible time, quantity or dish mismatch. The next priority is an unaided session with restaurant managers using their own de-identified service notes. Record time to an approved offer, missing fields and incorrect terms, then compare a form, the current rules and a live-model draft on the same notes before deciding whether a model improves the product.
