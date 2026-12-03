# Final Product Requirements Document: Day-Conflict Outfit Planner

**Author:** Gabriella "Brie" Farrell · **Course:** ESTM 60244, Generative AI · **Submitted prototype:** the checkpoint (Prototype Revision) version, unchanged

## 1. Problem and primary user

**User.** Grad students and early-career professionals whose day mixes hands-on settings (workshop, lab, fabrication space) with professional ones (interviews, sponsor calls, career fairs, dinners with advisors) and who cannot go home to change in between.

**Need.** These days have conflicting dress requirements. A workshop requires long pants, closed-toe shoes, tied-back hair and safety glasses. An interview or sponsor meeting expects a polished look. Event descriptions are usually messy ("meeting at 1", "dinner with advisor"), so the user has to guess what each event needs and then work out one outfit, plus what to bring or swap, that survives the whole day.

**Intended benefit.** One practical plan the night before: what to wear, what to bring, what to swap or layer, and which conflicts to plan around. The plan is meant to save time and prevent two failures, arriving under-dressed for a professional event and arriving in clothing that is unsafe in a shop.

## 2. Central user journey

1. The user enters a city and pastes tomorrow's events with times (for example, `Lab 9-11, class 1:00, dinner with advisor 6:00`). They can optionally add preferences (for example, "I run hot").
2. They click **Generate my outfit plan**. The app looks up tomorrow's forecast for the city.
3. The app returns one plan: a base outfit by body zone (Head, Torso, Legs, Shoes), bring / swap / layer actions with reasons, conflicts to plan around, and assumptions marked high or low confidence.
4. If the preferences conflict with a shop or lab event (for example, open shoes), a warning card appears.
5. The user can **Accept**, **Edit**, or **Reject** the plan. Reject opens "What should be different?" and the plan is regenerated using the user's note.

Live plans take about 15–25 seconds. Typical result: specific garments in every zone, safety items included for hands-on events, and vague events flagged as assumptions instead of guessed silently.

## 3. Features and status

| Feature | Status |
| --- | --- |
| Page, city field, events box, preferences box, example dropdown, Accept / Edit / Reject | **Functional** |
| Plan for events the user types | **Functional (live AI)** |
| Plans for the three dropdown examples (Class-only, Lab + interview, Weather swing + vague event) | **Simulated** (prewritten, labeled "Simulated example") |
| Tomorrow's forecast by city | **Functional** (live lookup), or labeled sample data for the examples; not AI |
| Weather tips (breathable fabrics, extra layer, rain reminder) | **Functional** (simple rules, not AI) |
| Safety warning for risky preferences | **Functional** (keyword rule, not AI) |
| Reject → "Try a different approach" | **Functional** (live AI regenerates using the user's note) |
| Calendar sync, morning or evening notifications, wardrobe photos, store links, multiple outfit options | **Planned**, not built |

Nothing in the "Planned" row is part of the submitted prototype.

## 4. AI role

**Task.** Read free-text, messy event descriptions; infer each event's setting, dress expectation and practical constraints; and reason across events to produce one combined plan with reasons and flagged assumptions.

**Inputs.** City, pasted events with times, an optional preferences note, and tomorrow's forecast (a plain lookup).

**Outputs.** Structured plan: Head / Torso / Legs / Shoes, bring-swap-layer actions, conflicts, and assumptions with high/low confidence.

**Place in the flow.** The AI runs after the user submits events and produces the plan the user then reviews. It is also used when the user rejects a plan and describes what should change.

**User control.** The user can edit any part, accept, or reject and regenerate. Every live plan is labeled "Live AI-generated. May be wrong; posted safety rules override."

**Why AI instead of rules, search or templates.** A template can cover known event types, and it does: the three dropdown examples are essentially templates. It cannot handle the real input, which is free text such as "meeting at 1" or "dinner with advisor." The product has to interpret what an unfamiliar event probably requires, notice that two events conflict, and explain its assumptions. Search returns generic outfit advice, not one plan for this specific day. The AI is useful because it reads unstructured descriptions and reconciles constraints. It is also the least reliable part, which is why the safety rules and user controls sit around it.

## 5. Implementation overview

- **Interface:** a single-page web app built with Replit Agent from my prompts. I did not hand-write the application code.
- **Data:** no accounts and no database. The app was built not to save or log what users type (per Replit Agent's report; I did not independently verify this).
- **Services:** a free weather lookup (Open-Meteo, no key) and a hosted AI model called from the server. The API key is stored in Replit Secrets and is not in the repository. Typed events and preferences are sent to the AI model, so users are told to enter only sample or made-up information.
- **Rule-based layer (separate from the AI):** a keyword check compares preferences (open shoes, sandals, shorts, loose clothing) against events (workshop, shop, lab, fab) and shows a warning. The AI prompt also requires specific garments and says shop and lab events always need long pants, closed-toe shoes, tied-back hair and safety glasses, even when preferences conflict.
- **Simulation:** the three dropdown examples are prewritten plans (Wizard-of-Oz style). They show the intended experience, not model behavior.

## 6. Evidence and decisions

Full detail is in [`revision.md`](./revision.md) (peer feedback response, test table, before-and-after comparison).

1. **Custom events needed live AI (decision).** Three of four peer reviewers could not tell how the product would handle an event it had not seen, because typing their own events only showed a "simulated" notice. I connected a live model for typed events and kept the examples simulated and labeled. *Evidence:* the live test (`Lab 9-11, class 1:00, dinner with advisor 6:00`) returned specific garments in all four zones, included the lab safety items, addressed all three events and marked class and dinner as low confidence. *Supports:* the experience is understandable and the AI can reconcile a lab and a dinner in one outfit. *Does not support:* that the plan is correct for a particular real shop.
2. **Testing found bugs that I fixed.** The Class-only example split one sentence across the Torso, Legs and Shoes rows, and the "please paste an event" error stayed on screen after the user started typing. Both were found by testing, not by trusting the builder's "fixes applied" message. Both were fixed and retested. I also replaced "Comfortable, business casual" in two rows of the vague-event example with specific items.
3. **Unsafe preferences needed a safeguard.** A reviewer's own preference ("loose clothes, open shoes") would be unsafe in a shop. In the risk test, the warning appeared immediately, the AI kept closed-toe shoes and rolled sleeves, and Edit and Reject stayed available.

**What remains uncertain.** In a three-run repeat of the same input, safety items stayed consistent, but specific garments varied and one run invented a preference I never entered. The safety warning is keyword-based and will miss unlisted phrasings. I tested only South Bend and a handful of inputs, and did not test on a phone or with a screen reader.

## 7. Limitations and next priorities

**Supported use.** Sample or made-up schedules for a single next day, in English, for one city at a time, in a browser.

**Known constraints.**
- Live output varies between runs and can state something the user did not say.
- The app does not know a specific shop's posted rules, and it assumes events are in person (it recommended a blazer for a dinner and did not ask whether an interview was virtual).
- Plans take about 15–25 seconds.
- The safety warning is keyword-based.
- Testing was early and narrow.

**Most valuable next step.** Let users mark each event as virtual or in person and enter their own shop rules, then test with real users' schedules and compare the plan with what they would have worn. After that: offering two or three options with short explanations of how they differ, and a morning notification or calendar sync. Both are planned only. Wardrobe photos and store links stay deferred for privacy and scope reasons.
