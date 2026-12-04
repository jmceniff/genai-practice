## Problem and primary user

HappyTable is aimed for restaurant managers at small restaurants who notice empty tables during weekly services and experience sunken costs in wasted inventory and wait staff. The manager has a short window to decide whether to offer out a discount and reduce the sunken costs that the restaurant is facing. The managers are aware of what is happening on the floor, but promoting the restaurant with a complete offer to increase customers is another task whilst in the middle of a service. The prototype tests how well a manager can boost the number of diners with a promotion, that is verified to reduce error the terms, all while seeing exactly what the diner on the other side of the app's interface reads.

The manager is the primary user on HappyTable, The diner view demonstrates the result of the manager’s decision with a feed that refreshes as promotions are added. In its current state HappyTable is not yet a booking platform or a live marketplace with official restaurants due to permission requirements. The checkpoint tests and feedback support decisions about the interface, not a claim that restaurants will fill more tables.

## Central user journey

1. **Creating a promotion:** The manager types a note which is scraped to fill in the platform's format or selects a sample and readily available offer.
2. **Review the draft:** The review displays the original note, a Simulated AI notice in response to the prompt as well as  the extracted fields scraped. With “we’re quiet from about half six, five tables open, take 15 percent off,” the platform collects five tables, a 6:30 p.m. start and 15% off, it leaves the missing end time for the manager to input themselves.
3. **Set the final terms:** The manager fills the gaps remaining if there was insufficient information gathered in the initial prompt, has the freedom to check or edit the generated wording, and finishes the process by hitting **Publish**. The prototype checks the time window and discount. An offer above 40% needs separate confirmation from the manager to ensure the offer wasn't created by mistake. If the copy contains a percentage that conflicts with the discount field, the manager must resolve it before publishing.
4. **View the result from the pov of the diner.** Switching the prototype to the Diner's feed shows the newly approved offer at the top of the feed in the same browser tab. The offer expires when its end time that was entered into the platform by the manager is reached. The demo in it's current state does not send it to other users or devices.

## Features and implementation status

| Feature | V2 status |
| --- | --- |
| Manager note and example inputs | Functional in the browser, however a blank note prompts the manager to enter text or choose an example. |
| Interpret everyday phrasing and write offer copy | Simulated, JavaScript looks for known expressions and fills the platform's template, there is no live AI model involved. |
| Review, correct and approve | Functional, with manual decisions, providing the manager with control over the count, times, discount, optional dish and final wording. |
| Publish, display and expire | HappyTable is Functional within the browser, with the feed currently implementing sample data. New offers disappear when the page is refreshed and are not shared to the public. |
| Live restaurant adoption | This feature is not yet implemented, there are no accounts signed up to the HappyTable service, no bookings, cross-device publishing or integration with restaurant systems. |

The checkpoint is a standalone HTML page with JavaScript, the manager form and diner feed are two views of the same page, which is unique to this current prototype. The browser processes the note, checks the edited terms and stores new offers for the current page session. No model or backend is connected at this point in time, and the [submitted V2 prototype](https://htmlpreview.github.io/?https://github.com/jmceniff/genai-practice/blob/96652b52ee5398d284991ed857c13d724e4899a6/index.html) has remained unchanged.

## Where AI could add value

The intended AI task is to interpret the manager's prompt wherein they describe the offer they wish to promote, and return editable fields for table count, offer window, discount and optional dish, plus a draft that the nearby diners can read. A template formats known values but cannot interpret the note on its own. A structured form and rules remain a credible alternative for HappyTable, they are predictable and may already be fast enough. A live model would only be worth adding if it reduces correction time for the manager's when formatting the offer without introducing plausible but incorrect terms. It would propose a draft for the managers, not decide what the restaurant promises to the diners.

## Evidence and decisions

- **Interpret common wording without filling gaps:** In a peer-review HappyTable was prompted from the perspective of the restaurant manager with an offer starting at “half six” with “five tables.” V1 of HappyTable detected the discount but missed the start time and table count, two crucial inputs. V2 improved on this oversight and picked up 6:30 p.m. and five tables, while both versions left the unspecified end time blank. The change makes that tested wording usable without teaching the prototype to guess an offer based on the input it was fed. 
- **Show that corrections reach the diner:** A reviewer filled in missing salmon-offer terms but the old warning and listing text did not update. V2 clears warnings after a valid edit and refreshes the generated copy. In the challenge test, publishing stopped until the missing terms were supplied. The diner feed then showed 25% off and “Featured dish: grilled salmon.”
- **Do not treat good-looking text as correct.** In the risk test, copy said both 15% and 50% while the actual field was 15%. V2 blocked the publication of such a large offer, even though the first percentage matched. Repairing the copy did not publish automatically, the manager had to press Publish again. The test verifies a narrow check, not every possible inconsistency in wording.

## Limits and next priority

The tests used fictional offers, simulated controls and a fixed clock. They show how the tested paths behave, not how quickly a manager can work during service, how a live model would behave, or whether diners would act on an offer. V2 cannot verify a restaurant’s actual table availability or stock, and the custom wording check does not cover every possible time, quantity or dish mismatch. The next priority is an unaided session with restaurant managers using their own de-identified service notes. Record time to an approved offer, missing fields and incorrect terms, then compare a form, the current rules and a live-model draft on the same notes before deciding whether a model improves the product.
