# Pawfect Bowl: Fresh Dog Meals, Built Around Your Dog

**A product concept and working prototype.** Not a launched business. All prices are sample prices for demo purposes, and no real orders or payments are processed.

**Created by:** Lavanya N ([GitHub](https://github.com/LavanyaNagaraju) · [LinkedIn](http://www.linkedin.com/in/lavanya-n-9428601b2)) and Anu Aradhya ([GitHub or LinkedIn link])

**Landing page:** https://pawwfectbowl.netlify.app/ · **Demo video:** [add link]

![Home](docs/home.png)
![Meals](docs/meals.png)
![Build a Meal](docs/build-a-meal.png)
![Cart](docs/cart.png)

---

## 1. Problem (hypothesis)

Urban pet parents in India may distrust the ingredients in kibble, and DIY fresh feeding is hard (what to feed, and how much). This is an assumption we have not validated yet. See the validation plan in section 8.

## 2. Target user and job to be done

**Persona (hypothetical):** Ananya, 29, Bengaluru, works in tech. She treats her Labrador as family and spends about ₹3–5k a month on food.

**Job to be done:** "When I'm busy, help me feed my dog something fresh and right-sized so I feel confident I'm being a good pet parent."

## 3. What the prototype does

**Home:** Headline "Fresh meals. Happier bowls.", pricing from ₹249 a meal, and two entry points: Build My Dog's Meal and Explore Meals. Three promises are shown: transparent ingredients, transparent pricing and no preservatives added.

**Meals:** Three ready-made bowls, each with a description, key ingredients, a size selector (Small, Medium, Large) and a price.

| Bowl | Key ingredients | Medium price |
|---|---|---|
| Chicken Bowl | Chicken, rice, carrot, green beans | ₹349 |
| Fish Bowl | Fish, sweet potato, spinach | ₹379 |
| Lamb Bowl | Lamb, quinoa, pumpkin | ₹399 |

Each card offers **Quick Select** (add the bowl as shown) and **Customize** (open the builder).

**Build a Meal:** A five-step guided builder with a live Meal Summary and price on the side.

| Step | Options and price |
|---|---|
| 1. Dog size | Small −₹80, Medium (base), Large +₹80 |
| 2. Protein | Chicken ₹329, Fish ₹359, Lamb ₹379 |
| 3. Base | Rice, Sweet potato +₹10, Quinoa +₹10, Millet |
| 4. Vegetables (optional) | Carrot, Green beans, Spinach, Pumpkin, Peas (+₹10 each) |
| 5. Add-ons (optional) | Boiled egg +₹25, Fish oil +₹30, Probiotic +₹35, Bone broth +₹40 |

**Cart:** Line items with quantity controls, Remove, a running total and a Checkout button.

**Checkout:** [Describe what it collects and what happens at the end, for example "collects name and address; shows an order confirmation; no payment is taken".]

**Other pages:** About, FAQ and Contact. [Add one line on what each contains.]

*Why the Meals prices differ from the builder:* a ready-made bowl's price is the protein's base price plus its two included vegetables (₹10 each). For example, Chicken ₹329 + 2 vegetables = ₹349.

## 4. Product decisions visible in the prototype

| Decision | Why | Trade-off |
|---|---|---|
| Only 3 proteins | Simpler sourcing, less waste, easier choice | Limited variety; allergy coverage |
| Ingredients shown on every meal card | Builds trust in a sceptical category | None significant |
| Price shown live while building | No surprises at checkout; transparent pricing is a core promise | Exposes pricing to competitors |
| Five short steps with optional steps clearly marked | Keeps each decision small and lets people skip extras | More steps than a single form |
| Size-based pricing (Small −₹80, Large +₹80) | A simple way to right-size the meal and the price | A rough proxy for real portion needs |
| Quick Select next to Customize | Serves repeat or busy users who don't want to build a meal | Two paths to maintain |

## 5. What is not built yet (planned)

- Dog profile (breed, age, weight, activity) and **calorie-based portions**, which is the main differentiator in our concept
- 7, 14 and 30-day plans with discounts, and subscription pause or skip
- Real payments (for example Razorpay), login and WhatsApp order updates
- Vet-approved allergy filter
- Order tracking and an analytics dashboard

### Prioritisation of planned features (RICE, our estimates)

| Feature | Reach | Impact | Confidence | Effort | Score |
|---|---|---|---|---|---|
| Real payments (Razorpay) | 100% | 3 | 90% | 2 | 135 |
| Subscription pause/skip | 60% | 2 | 80% | 3 | 32 |
| Vet-approved allergy filter | 30% | 3 | 70% | 3 | 21 |
| Referral programme | 40% | 2 | 50% | 2 | 20 |

Scores are our own estimates, not measured data. Payments score highest, but we would validate demand before handling real money.

## 6. What we would improve next

- **Personalisation:** replace "dog size" alone with a short dog profile, then calculate the portion from it.
- **Cart:** merge identical meals into one line with a quantity of 2, instead of two separate lines.
- **Meals page:** show the included vegetables next to the price, so it is clear why the card price is higher than the builder's base price.

## 7. Planned metrics

- **North Star:** weekly delivered bowls per active dog
- **Funnel:** Home → Build a Meal → Add to Cart → Checkout → Order
- **Guardrails:** refund rate, on-time delivery, allergy-related complaints
- **Business:** average order value, repeat rate, CAC payback

## 8. Validation plan (next step)

1. Interview 10–15 dog owners about how they feed today and what they distrust.
2. Run a short survey (target 50+ responses) on interest and willingness to pay.
3. Launch a landing page with a waitlist and measure sign-ups.
4. Run a small pilot with 5–10 dogs before building operations.

## 9. Risks

Pet-nutrition claims (regulatory and medical), cold-chain logistics, allergy safety and customer acquisition cost in a niche market.

---

## Run it locally

Requires Node.js 18 or newer.

```bash
cd pawfect-bowl/pawfect-bowl
npm install
npm start
```

Open http://localhost:3000. In GitHub Codespaces, open the **Ports** tab and click the globe icon next to port 3000. The link only works while the Codespace is running.

## Tech

[Confirm each item against `package.json` and `server.js`.] Node.js with Express, a SQLite database file (`pawfect.db`, with `schema.sql`), and a front end in the `public` folder. AI tools (ChatGPT, Bolt AI) helped plan the structure, draft copy and generate parts of the code. [Say exactly what Lavanya and Anu wrote versus what AI generated.]

## What we learned

[1–2 lines.]
