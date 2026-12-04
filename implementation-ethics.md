# HappyTable | Implementation and Ethics
Jack McEniff · ESTM 60244 · December 2026

## Product judgment

I placed focus on the restaurant managers because they are the person who knows best when a few tables are going to be empty and can decide whether an offer makes sense. I wanted to test whether a manager could put a quick service note into HappyTable and get to an offer they would actually be willing to put the restaurant’s name on? A broad chatbot or a booking app would have added work without answering that question. The intended AI job is to take the note apart and turn it into editable terms and a draft. I deliberately left publishing as a separate decision for the manager.

The checkpoint changed what I paid attention to. Drafting an offer looked like the hard part at first. In peer review, a comment about a salmon offer showed that even when the manager supplied the missing end time and discount, the old warning and wording stayed on screen. The problem was not just that the system missed information. The manager’s correction did not reliably reach the result. V2 updates the generated copy when the manager fixes a field, and the diner view makes it possible to check what the approved offer actually says.

## Building with AI

I used Claude to help generate the first HTML and JavaScript and the initial V2. It let me try the flow quickly, but getting an output was not the same as getting something I was happy to use. When I asked Claude to improve a bland, dark, interface, the result still looked too dark to me and introduced errors. I used ChatGPT Codex to help improve the interface and the revised flow. I relied on the peer examples and repeatable checks of the page logic to see whether changes addressed the reported problems, rather than judging them by screenshots alone.

Claude also recommended leaving the diner view out because my original scope focused on managers, introducing pushbacks and delays, making the uilding phase frustrating. Claude had misunderstood my request, I was not trying to build a second product, I wanted to see what the manager's approval meant on the other side of Publish. I kept it to a read-only feed in the same tab and left out accounts and bookings. That made it possible to check that the manager’s corrections reached the diner without committing to a live marketplace.

## Risks, safeguards and limits

**Platform over-reliance:** A diner who sees 50% off will be making an effort to go to the restaurant, and will therefore be expecting that price to be legitimate. In the case of publishing an offer with incorrect terms, the manager would have to honour a discount they did not intend or disappoint a customer at the door. V2 attempts to reduce this risk by displaying the original note as well as editable fields, and it checks for conflicting percentages before publishing. In the case that the manager made a mistake inputting any offers, the AI check stopped publication and let the manager repair the wording.

**Privacy and disclosure of operational information.** A real manager might include a customer name, staff details or a reason why service is quiet. A future AI service could receive that information, or a draft could accidentally carry an internal detail into the public offer, affecting the people named in the note and the restaurant. V2 is browser-only, uses sample notes for evaluation, and has no live model receiving them. The review step lets the manager see the proposed diner copy before publication, but it is not an automatic privacy filter. The checkpoint tests did not measure accidental disclosure. Before sending real notes to a model, I would specify what fields the service actually needs, test whether the draft can omit irrelevant personal details, and define what is retained and for how long. I would keep sample or de-identified information in public materials.

## Two course concepts

**Simulating AI before connecting a model**. In HappyTable, I used JavaScript rules and a text template instead of a live model, which allowed me to test whether a manager could fill in a missing end time and see their edits appear in the diner feed. In the “half six, five tables” test, the revised rules picked up the start time and table count that V1 missed. That shows the revised prototype handled that example, but it doesn’t tell me how a live model would handle other managers’ notes.

**Human oversight (Problem Framing and Prototype Revision).** Keeping a person in the loop only helps if that person can see what went wrong and change it. Showing the original note beside the editable fields makes the check possible. Requiring a separate Publish action makes it clear whose decision it is. I would still keep rule-based checks around a future model, because the manager is reviewing an offer in the middle of a shift, not sitting down to audit each line.

## Entrepreneurial learning

The next thing I would test is whether a manager can get a correct offer out during a busy shift more easily than they can fill out a short form. I would give managers their own notes and compare the current rules, a form and a model draft. I would record how long they take, what they have to retype and, most importantly, what wrong details slip through. If the model produces confident errors without saving meaningful time, I would stick with a form or rules.

I can apply the same lesson to my NewMATTER capstone. An interior panel can look promising in a sample without having passed the checks that would make an RV manufacturer or architect choose it. I need to separate interest in the idea from the evidence needed for a trial, like what happens around fasteners or with moisture in a specific application. In both projects I would rather test the decision someone actually has to make than add polish before I know which uncertainty matters.
