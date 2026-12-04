# Pawfect Bowl: Fresh Dog Meals, Built Around Your Dog

**A product concept and working prototype.** Not a launched business. All prices are sample prices for demo purposes, and no real orders or payments are processed.

**Created by:** Lavanya N and Anu Aradhya

---

## 1. Problem (hypothesis)

Many urban dog owners in India want to provide fresh meals for their dogs but may struggle with three things:
- Understanding the ingredients in commercially available food.
- Determining appropriate food portions for their dogs.
- Finding convenient and affordable fresh-food options.
Pawfect Bowl explores whether a personalised meal experience with visible ingredients, clear pricing and portion recommendations can make feeding decisions easier.

This is an initial problem hypothesis that requires validation through customer interviews and market research.

## 2. Target user and job to be done

**Hypothetical Target Persona:** Ananya, 29, Bengaluru, works in tech. She treats her Labrador as family and spends about ₹3–5k a month on food.

**Job to be done:** "When I'm busy, help me feed my dog something fresh and right-sized so I feel confident I'm being a good pet parent."

**Pain points:**
- Doesn't always have time to prepare fresh meals.
- Finds it difficult to determine appropriate portions.
- Wants to understand ingredients before purchasing.
- Wants predictable monthly food expenses.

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

**Product rationale:** These decisions were made to keep the initial prototype simple, demonstrate the core meal discovery and customisation experience, and reduce friction in the customer journey. Some decisions, particularly size-based pricing and the absence of dog profiling, are temporary simplifications rather than the intended final product experience.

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
- **Funnel:** Home → Build a Meal → Add to Cart → Checkout → Order Confirmation
- **Guardrails:**
  
  - **Refund rate:** Percentage of orders refunded.
  
  - **On-time delivery:** Percentage of orders delivered within the promised delivery window.
  
  - **Allergy-related complaints:** Number or rate of complaints associated with allergens or food reactions.
- **Business:** average order value, repeat rate, CAC payback

## 8. Validation plan (next step)

| Experiment | What you want to learn |
|---|---|
| Interview 10–15 dog owners | Understand current feeding habits, food preferences, spending, and problems with existing dog-food options |
| Survey 50+ dog owners | Identify demand for fresh dog meals, preferred proteins, pricing expectations, and purchase frequency |
| Landing page with a waitlist | Measure initial interest in Pawfect Bowl and understand how many visitors are willing to share their details for future updates |
| Prototype usability testing with 5–10 dog owners | Evaluate whether users can discover meals, customise a bowl, understand pricing, and complete the checkout flow without confusion |
| Small pilot with 5–10 dogs | Assess customer satisfaction, meal acceptance, delivery experience, and operational feasibility before considering a wider launch |

## 9. Risks

| Experiment | What you want to learn |
|---|---|
| Interview 10–15 dog owners | Understand current feeding habits, food preferences, spending, and problems with existing dog-food options |
| Survey 50+ dog owners | Identify demand for fresh dog meals, preferred proteins, pricing expectations, and purchase frequency |
| Landing page with a waitlist | Measure initial interest in Pawfect Bowl and understand how many visitors are willing to share their details for future updates |
| Prototype usability testing with 5–10 dog owners | Evaluate whether users can discover meals, customise a bowl, understand pricing, and complete the checkout flow without confusion |
| Small pilot with 5–10 dogs | Assess customer satisfaction, meal acceptance, delivery experience, and operational feasibility before considering a wider launch |

---

## Run it locally

Requires Node.js 18 or newer.

```bash
cd pawfect-bowl/pawfect-bowl
npm install
npm start
```

Then open `localhost:3000` in your browser. In GitHub Codespaces, open the **Ports** tab and click the globe icon next to port 3000. It only works while the Codespace is running.
