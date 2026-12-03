# AI-Use Disclosure

## Tools used

- **Claude (Anthropic)** as a planning and writing assistant: fill in holes in my Problem Framing document, writing build prompts, test plans, and documentation drafts.  
- **Replit Agent** to generate and modify the web app code from the prompts I pasted.  
- **A generative AI model inside the product** (see "AI inside the product" below) for plans based on a user's own typed schedule.

## Development assistance

- **Design and scoping:** Claude helped narrow a broad idea (weather, calendar sync, color matching, wardrobe photos) to one core flow: paste a day's events and get one plan that reconciles conflicting dress requirements.  
    
- **Code:** Replit Agent wrote and edited the app from my prompts. I did not hand-write the application code.  
    
- **Testing:** Claude helped design test cases that would cover my peer reviewers' tests and suggestions. I used that to guide my tests.  
    
- **Writing:** Claude helped drafted the README, `revision.md`, and this disclosure from my inputs and test results. I reviewed and edited them for accuracy.  
    
- **Final project update:** Claude also helped draft `prd-final.md`, [`implementation-ethics.md`](http://implementation-ethics.md), from my existing project documents and test results. I reviewed and edited them for accuracy. The prototype and tests are unchanged from the checkpoint.

## Representative prompts

1. **Scope prompt (Problem Framing):** *"I like the day-conflict planner: it reads messy event descriptions, infers dress expectations, and suggests bring/swap/layer. It is literally me right now."*  
   - *Produced:* a one-flow product direction and a draft framing document.  
   - *What I changed:* I supplied my own week as the evidence and chose to leave out calendar sync and wardrobe photos.  
2. **Build prompt (first slice):** Asked Replit Agent for a single-page app with a city field, events textarea, three example scenarios with prewritten plans, an empty-input error, and Accept / Edit / Reject controls, with no accounts, database or API keys.  
   - *Produced:* the first working slice.  
   - *What I changed:* I rejected a first layout with too many buttons and asked for a simpler page, and I replaced the AI-suggested blazer swap with my own plan (treat the interview as Zoom, so only the top changes).  
3. **Revision prompt:** Asked Replit Agent to call a live AI model for custom events, return structured JSON (Head/Torso/Legs/Shoes, bring-swap-layer, conflicts, assumptions with confidence), require specific garments, and always keep shop safety rules; plus a rule-based safety warning for risky preferences.  
   - *Produced:* the live-AI flow and warning card.  
   - *What I changed:* after testing, I asked for follow-up fixes to the vague-event wording, a stale error message, and a Class-only plan that split one sentence across three rows.

## Human judgment (suggestions I rejected, corrected, or revised)

- **Rejected:** An early suggestion to sync with Google Calendar and add color matching and a wardrobe upload. I kept these as future work to avoid scope creep and privacy risk.  
- **Corrected:** The first build used a blazer swap for the interview. I corrected this to my real situation: a Zoom interview needs only a nicer top, and the same lightweight long pants work in the shop.  
- **Corrected:** A Replit-reported "both fixes applied" was not enough; I verified by testing, which is how the Class-only fragment bug and the stale error message were found.  
- **Rejected feedback (deferred):** Reviewers asked for photos of real clothes and store links. I deferred them because they conflict with my privacy-first scope.

## Verification

- I ran five distinct test cases plus three repeat runs of the live AI, and recorded actual results in `revision.md`.  
- I checked that no API key is in the repository: the key is stored only in Replit Secrets.  
- **Still needs checking:** the correctness of plans for a specific real shop or workplace; whether the AI handles in-person vs. virtual events; behavior with unusual schedules, other cities, other languages, and on phones or screen readers. AI output is not guaranteed to be consistent: in one repeat run it stated a user preference that I never entered.

## AI inside the product

- **Task:** Read a free-text schedule, infer what each event likely requires (setting, dress expectation, practical constraints), and generate one combined outfit plan with reasons and flagged assumptions.  
- **Inputs:** City, pasted events with times, an optional preferences note, and tomorrow's forecast (a simple lookup, not AI).  
- **Outputs:** Base outfit by body zone (Head, Torso, Legs, Shoes), bring / swap / layer actions with reasons, conflicts to plan around, and assumptions marked high or low confidence.  
- **User control:** The user can Edit any part, Accept, or Reject the plan. The page states that posted safety rules override suggestions.  
- **Implementation status:** *Live AI* for events the user types. *Simulated (prewritten)* for the three dropdown examples. The weather tips are simple rules, not AI. The safety warning for risky preferences is a keyword rule, not AI. The app has no accounts or database and was built not to save or log what users type (per Replit Agent's report; I did not independently verify this). The text a user types is sent to an AI model to generate the plan, so users should enter only sample or made-up information.