# Brief patterns

These are example descriptions, not claims about a particular site. Check that the product, plan or flow exists before saving. Keep the labels if useful; write the substance in the target page's language (German for a German page, English for an English page) unless the user requests another language.

## Checkout: when does delivery change the decision?

**Goal:** A first-time shopper wants to know the delivered price of one enamel mug before deciding whether to buy.

**Path:**
1. Search for `enamel mug`, open one matching product, and note the price shown there.
2. Add one mug to the basket. Open the delivery estimator and enter postal code `1010` if it is offered.
3. Reach the guest checkout summary if accessible without identifying or payment details. Note the earliest state where item price, delivery and total appear together. If the total is gated, record the gate instead of bypassing it.

**Focus on:**
- Would someone mistake the product price for the final price? What words or amounts change between product, basket and summary?
- On a narrow screen, is the delivery estimate readable beside its label, and can the visitor distinguish “continue” from placing an order?

**Stop when:** The delivered total is visible or the next step requires personal or payment details. Do not sign in, create an account or place an order.

Suggested setting: `phone-393` for a mobile checkout question. Add desktop only if the comparison merits a second run.

## SaaS pricing: compare plans, not every marketing page

**Goal:** An operations lead needs to decide which self-service plan covers six editors for no more than €120 per month on monthly billing.

**Path:**
1. Reach pricing, select monthly billing and compare the two lowest-priced paid tiers. Open the feature comparison and locate the editor limit for both.
2. Look for how each tier prices six editors; enter `6` if the page offers a seat selector. Open the billing conditions for the qualifying tier, if one exists.

**Focus on:**
- Can the visitor distinguish a monthly payment from an annual price shown per month?
- Is there enough visible evidence to recommend a tier, or is an important limit or fee undisclosed?

**Stop when:** Both tiers have been considered and a choice or a specific evidence gap can be explained. Do not start a trial, sign up or contact sales.

## Angebotsrechner: bis in das Formular gehen

**Goal:** Eine Mieterin in Wien möchte für 55 m² den voraussichtlichen Reinigungspreis erfahren, ohne eine Anfrage zu versenden.

**Path:**
1. Den Rechner für eine einmalige Wohnungsreinigung öffnen. Als fiktive Testdaten die PLZ `1010` und eine Fläche von `55` m² verwenden.
2. Im Flächenfeld zunächst `0` eingeben, das Feld verlassen und den Hinweis beobachten; dann auf `55` korrigieren. Zur unverbindlichen Vorschau wechseln, sofern das ohne Kontaktangaben möglich ist.

**Focus on:**
- Erklärt der Hinweis am Feld, welcher Wert zulässig ist und wie man den Fehler behebt?
- Ist erkennbar, welche Leistungen im Schätzpreis enthalten sind und ab wann die Anfrage verbindlich wäre?

**Stop when:** Die Vorschau erscheint oder der nächste Schritt verlangt Kontaktdaten oder das Absenden einer Anfrage. Keine echten Daten eingeben, keine Anfrage senden und keinen Termin buchen.

If the actual goal is to **test delivery of a lead**, clarify authority and environment first. Never use real data. If the form requires an email address, wait for the user to supply an approved test address before composing the final brief. Include that address in the Path.

Only with approval, replace the no-submit route and stop with a narrow staging-only instruction, for example: “On the staging contact form only, use the test name `Example Visitor` and message `Form review`. Submit one test lead. Stop at confirmation; do not retry if delivery is unclear.” Don't append this to a brief that still forbids submission.

## Figma click-dummy: a mocked booking is meant to finish

**Goal:** A visitor wants to complete the prototype's sample appointment booking and recognize the confirmation.

**Path:**
1. From the prototype entry frame, pick the offered service and first available mock time. Scroll frames whose bottom edge cuts off options.
2. Follow the mock details and review screens using offered choices, not typed text. If Next stays disabled, look for a required checkbox. If a target is unclear, click a non-interactive spot so Figma flashes the hotspots.
3. Continue through the mocked booking button to its confirmation and follow the prototype to its end. Note the last reachable frame if blocked.

**Focus on:**
- Is the selected time still clear on review? Does the final frame distinguish confirmation from a request awaiting approval?
- Which next step, if any, only became discoverable with the hotspot hint?

**Stop when:** The mock ends, loops back or is clearly stuck. Stay inside the prototype; never continue into a live booking site.

Use the supplied Figma prototype link as `startUrl`; choose `phone-393` for a phone frame, or the matching laptop profile for a desktop frame.

## Static screenshots: review what is visible

**Goal:** A returning subscriber is trying to understand from these three renewal screens which amount will be charged next month.

**Focus on:**
- Which amount reads as the total rather than a discount or a previous price? Quote the label and identify the screen by its supplied order.
- Is the renewal date visually associated with that amount? Which details are missing or hard to read?

Use ordered domain image IDs and on-demand mode. No Path or Stop when is needed. A visible button is evidence of a label, not evidence that it works; “not visible in the supplied screens” is a valid finding.

## Quick rewrites

| Weak instruction | Better instruction | Why |
| --- | --- | --- |
| “Audit our site for trust.” | “Reach the warranty terms for one refurbished laptop. Can the buyer tell who pays return shipping?” | A destination for the browser; a question for the analyzer. |
| “Search near the persona's home.” | “In the store locator, enter postal code `1010`; open one result.” | A literal input and count, independent of persona or URL. |
| “Click the third blue button, then the arrow.” | “Reach the order summary; if checkout requires sign-in, note the gate and stop.” | Milestones survive layout changes and capture friction. |
| “See if cancellation works on these images.” | “From the cancellation screen, what indicates whether access ends now or at renewal?” | Visual evidence can answer the second question without a transition. |

## Compiler check before preview

Read just the `description`, without the settings. Could two readers independently identify the same:

- **objective** (one outcome) and **executionMode** (actionable destination/action/outcome, otherwise observe-only; images always observe-only)?
- **authoredSteps** (ordered milestones, counts, conditional branches) and **coverage** (concrete views or states to open or observe)?
- **operationalInputs** (literal values and capabilities explicitly present here, not in the URL, persona or domain background)?
- **boundaries** (limits on data and actions), **consequentialAuthorizations** (which persistent change, if any, is explicitly permitted), and **stopBoundary** (the exact end condition)? A prohibition overrides permission. Ambiguous authority is not permission.
- **analysisQuestions** (judgments supported by evidence from those states, never extra browsing instructions)?
