# HappyTable | Implementation and Ethics
Jack McEniff · ESTM 60244 · December 2026

## Product judgment

I chose to focus on the front-of-house manager because they are the person who knows a few tables are empty and can decide whether an offer makes sense. The task I wanted to test was narrow: could a manager put a quick service note into HappyTable and get to an offer they would actually be willing to put the restaurant’s name on? A broad chatbot or a booking app would have added work without answering that question. The intended AI job is to take the note apart and turn it into editable terms and a draft. I deliberately left publishing as a separate decision for the manager.

The checkpoint changed what I paid attention to. Drafting an offer looked like the hard part at first. In peer review, a comment about a salmon offer showed that even when the manager supplied the missing end time and discount, the old warning and wording stayed on screen. The problem was not just that the system missed information. The manager’s correction did not reliably reach the result. V2 updates the generated copy when the manager fixes a field, and the diner view makes it possible to check what the approved offer actually says.

## Building with AI

I used Claude to help generate the first HTML and JavaScript and the initial V2. It let me try the flow quickly, but getting an output was not the same as getting something I was happy to use. When I asked Claude to improve a dark, flat-looking interface, the result still looked too dark to me and introduced errors. I used ChatGPT Codex to help improve the interface and the revised flow. I relied on the peer examples and repeatable checks of the page logic to see whether changes addressed the reported problems, rather than judging them by screenshots alone.

Claude also recommended leaving the diner view out because my original scope focused on managers. I kept a small version of it. I was not trying to build a second product; I wanted to see what the manager's approval meant on the other side of Publish. I kept it to a read-only feed in the same tab and left out accounts and bookings. That made it possible to check that the manager’s corrections reached the diner without committing to a live marketplace.

## Risks, safeguards and limits

**Wrong offer terms and over-reliance.** A diner who sees 50% off might go to the restaurant expecting that price. The manager then has to honour a discount they did not intend or disappoint a customer at the door. Fluent wording makes the error easy to overlook. V2 shows the original note and editable fields, and it checks for conflicting percentages before publishing. In the [checkpoint risk test](README.md#evaluation), manually entered copy contained both 15% and 50%; the field said 15%. The check stopped publication and let the manager repair the wording. The repaired copy still needed a separate Publish action. That shows the safeguard can prevent one real kind of error. It does not show that the manager will always notice the wrong time or dish, or that a confirmed discount makes business sense.

**Privacy and disclosure of operational information.** A real manager might include a customer name, staff details or a reason why service is quiet. A future AI service could receive that information, or a draft could accidentally carry an internal detail into the public offer. That affects the people named in the note and the restaurant. V2 is browser-only, uses sample notes for evaluation, and has no live model receiving them. The review step lets the manager see the proposed diner copy before publication, but it is not an automatic privacy filter. The checkpoint tests did not measure accidental disclosure. Before sending real notes to a model, I would specify what fields the service actually needs, test whether the draft can omit irrelevant personal details, and define what is retained and for how long. I would keep sample or de-identified information in public materials.

## Two course concepts

**Wizard-of-Oz prototyping (First Working Slice).** HappyTable uses rules and a template to show the AI experience before connecting a model. A reviewer can still test how the app handles a missing end time and whether edits reach the diner. The “half six, five tables” before-and-after result shows that the revised rules handle that example. It cannot establish how a live model would perform on other managers’ notes. That difference helped me use the checkpoint evidence without making a claim it could not support.

**Human oversight (Problem Framing and Prototype Revision).** Keeping a person in the loop only helps if that person can see what went wrong and change it. Showing the original note beside the editable fields makes the check possible. Requiring a separate Publish action makes it clear whose decision it is. I would still keep rule-based checks around a future model, because the manager is reviewing an offer in the middle of a shift, not sitting down to audit each line.

## Entrepreneurial learning

The next thing I would test is whether a manager can get a correct offer out during a busy shift more easily than they can fill out a short form. I would give managers their own notes and compare the current rules, a form and a model draft. I would record how long they take, what they have to retype and, most importantly, what wrong details slip through. If the model produces confident errors without saving meaningful time, I would stick with a form or rules.

I can apply the same lesson to my NewMATTER capstone. An interior panel can look promising in a sample without having passed the checks that would make an RV manufacturer or architect choose it. I need to separate interest in the idea from the evidence needed for a trial, like what happens around fasteners or with moisture in a specific application. In both projects I would rather test the decision someone actually has to make than add polish before I know which uncertainty matters.
