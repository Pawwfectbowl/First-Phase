# Pawfect Bowl: Fresh Dog Meals, Built Around Your Dog

**A product concept and working prototype.** Pawfect Bowl explores a personalised fresh-meal experience for dogs, with meal selection, portion estimates and transparent pricing.

**Project status:** Prototype only. This is not a launched business. Prices are illustrative, orders are demo records, and no real payments or food deliveries are processed.

**Created by:** Lavanya N and Anu Aradhya

---

## 1. Problem Statement (Hypothesis)

Many urban dog owners in India want to provide fresh meals for their dogs but may struggle with three things:

- Understanding the ingredients in commercially available food.
- Determining appropriate food portions based on their dog's needs.
- Finding convenient and affordable fresh-food options.

Pawfect Bowl explores whether a personalised meal experience with visible ingredients, estimated portions and transparent pricing can make feeding decisions easier.

This is an initial problem hypothesis that requires validation through customer interviews and market research.

## 2. Target User and Job to Be Done

**Hypothetical Target Persona:** Ananya, 29, Bengaluru, works in tech. She treats her Labrador as family and spends approximately ₹3,000–₹5,000 per month on dog food.

**Job to Be Done:**

"When I'm busy, help me feed my dog something fresh and right-sized so I feel confident I'm being a good pet parent."

**Customer Pain Points:**

- Doesn't always have time to prepare fresh meals.
- Finds it difficult to determine appropriate food portions.
- Wants to understand ingredients before purchasing.
- Wants predictable monthly food expenses.

## 3. What the Prototype Does

Pawfect Bowl provides a six-stage customer journey, from entering a dog's details to viewing a demo order confirmation.

### 3.1 Welcome Page

- Headline: "Fresh meals. Happier bowls."
- Starting price displayed from ₹249 per meal.
- Primary action: Build My Dog's Meal.
- Introduces the concept of meals sized around a dog's estimated calorie needs.

### 3.2 Dog Profile

Customers can enter:

| Field | Description |
|---|---|
| Dog's name | Name of the dog |
| Weight | Dog's weight in kilograms |
| Activity level | Low, Normal or High |
| Allergies | Optional free-text allergy information |

The backend calculates an estimated daily calorie requirement using the dog's weight and selected activity level.

**Important limitation:** The calorie calculation is a prototype estimate, not a veterinary-approved nutritional recommendation. Allergy information is collected but is not currently used to filter meals or prevent unsuitable selections.

### 3.3 Meal Selection

Customers can choose from three meals:

| Meal | Key Ingredients | Price per Meal |
|---|---|---:|
| Chicken Bowl | Chicken, carrot, spinach, rice, flaxseed | ₹249 |
| Fish Bowl | Fish, pumpkin, peas, sweet potato, fish oil | ₹279 |
| Lamb Bowl | Lamb, beetroot, green beans, millet | ₹329 |

The meal cards display the ingredients and price before the customer proceeds.

### 3.4 Meal Customisation

Customers can customise their selected meal using the following options:

**Base selection:**

- Rice
- Millet
- Sweet potato

**Optional add-ons:**

| Add-on | Additional Price |
|---|---:|
| Pumpkin | ₹20 |
| Boiled egg | ₹25 |
| Fish oil | ₹30 |
| Probiotic | ₹35 |

The prototype displays a meal summary with:

- Estimated portion per meal in grams.
- Two meals per day.
- Subtotal.
- Subscription discount.
- Final estimated price.

**Subscription plan options:**

| Plan | Discount |
|---|---:|
| 7 days | 0% |
| 14 days | 5% |
| 30 days | 10% |

The selected base is saved with the order, but it does not currently change the meal price.

### 3.5 Checkout

The checkout form collects:

- Customer name.
- Phone number.
- Delivery address.

When the customer submits the form, the backend creates a demo order and stores the order details in the SQLite database.

No payment gateway is integrated, and no actual payment is processed.

### 3.6 Order Confirmation and Tracking

After submitting the checkout form, customers see:

- Order ID.
- Selected meal.
- Dog's name.
- Selected plan duration.
- Order total.
- Simulated order status.

The prototype automatically advances the displayed status based on elapsed time:

1. Placed
2. Preparing
3. Out for delivery
4. Delivered

This is simulated tracking for demonstration purposes. It is not connected to a real delivery or operations system.

### 3.7 PM Metrics Dashboard

The prototype includes a separate dashboard available at `/metrics.html`.

It displays:

- Total demo orders.
- Average Order Value (AOV).
- Gross Merchandise Value (GMV).
- Average subscription plan duration.
- Customer journey funnel.

The dashboard uses events collected through the backend and order records stored in the database.

These figures represent prototype activity and demo data, not actual business performance.

## 4. Product Decisions

| Decision | Why | Trade-off |
|---|---|---|
| Three protein options | Keeps initial meal selection simple and limits the number of choices | Limited variety for customers with specific preferences |
| Dog profile before meal selection | Provides basic information for estimating calorie requirements | Adds an onboarding step before customers can explore meals |
| Weight and activity-based calorie estimate | Demonstrates a more personalised experience than a generic meal selection | Estimates require professional nutritional validation |
| Ingredients shown on meal cards | Helps customers understand meal composition before selecting | Ingredient information must remain accurate and updated |
| Optional add-ons | Allows customers to customise meals based on preferences | Increases the number of possible meal combinations |
| 7-, 14- and 30-day plans | Demonstrates how longer plans can encourage commitment through discounts | Subscription management and fulfilment are not yet implemented |
| Live price summary | Makes the estimated order cost visible before checkout | Pricing logic must remain consistent across the frontend and backend |
| Separate PM dashboard | Demonstrates how product teams can monitor customer journey and business metrics | Current dashboard has limited metrics and no date filters |

**Product rationale:** The prototype focuses on demonstrating the core customer journey: dog profiling, meal discovery, customisation, pricing and order placement. Some features use simplified logic and require further validation before they could support a real commercial product.

## 5. Planned Features and Prioritisation

The following capabilities are not yet implemented or require further development:

- Vet-reviewed calorie and portion recommendations.
- Allergy-aware meal filtering and ingredient suitability checks.
- Real payment integration, such as Razorpay.
- Customer login and saved dog profiles.
- Subscription management, including pause, skip and renewal.
- WhatsApp order updates.
- Real-time order tracking connected to delivery operations.
- Referral programme.
- Expanded product analytics and reporting.

### Prioritisation of Planned Features (RICE Estimates)

| Feature | Reach | Impact | Confidence | Effort | Score |
|---|---:|---:|---:|---:|---:|
| Real payments (Razorpay) | 100% | 3 | 90% | 2 | 135 |
| Subscription pause/skip | 60% | 2 | 80% | 3 | 32 |
| Vet-approved allergy filter | 30% | 3 | 70% | 3 | 21 |
| Referral programme | 40% | 2 | 50% | 2 | 20 |

Scores are estimates for prioritisation, not measured data. The scores use the RICE formula:

**RICE Score = (Reach × Impact × Confidence) / Effort**

Payments have the highest estimated score, but customer demand, operational readiness and payment requirements would need to be validated before implementation.

## 6. What We Would Improve Next

### Personalisation
- Collect additional dog information, such as breed, age and health-related dietary requirements.
- Validate the calorie and portion calculation with qualified veterinary nutrition professionals.
- Use allergy information to support safer meal discovery only after appropriate professional review.

### Pricing and Customisation
- Decide whether base options should have different prices.
- Ensure the selected base is reflected consistently in the price calculation.
- Show a clear breakdown of meal price, add-ons and subscription discounts.

### Checkout and Orders
- Add stronger customer and order validation.
- Improve phone number and delivery address validation.
- Replace the test-payment wording with a clear demo-order action.
- Distinguish demo order status from real payment and delivery status.

### Product Analytics
- Add date filters to the PM dashboard.
- Track base and add-on selections.
- Add more detailed funnel and conversion reporting.
- Track repeat orders and subscription behaviour when those capabilities are implemented.

## 7. Product Goals and Success Metrics

### North Star Metric

**Weekly delivered bowls per active dog**

This metric represents the intended long-term value delivered to customers through regular meal fulfilment. It cannot currently be measured by the prototype because real deliveries are not implemented.

### Customer Journey Funnel

The current prototype tracks these events:

Home Visit → Dog Profile Completed → Meal Selected → Checkout Started → Order Placed

| Funnel Event | What It Measures |
|---|---|
| `view_home` | Customer visits the welcome page |
| `dog_profile_done` | Customer completes the dog profile |
| `meal_selected` | Customer selects a meal |
| `checkout_started` | Customer proceeds to checkout |
| `order_placed` | Demo order is created successfully |

### Guardrail Metrics

- **Refund rate:** Percentage of orders refunded. Relevant after real payments and fulfilment are introduced.
- **On-time delivery:** Percentage of orders delivered within the promised delivery window. Requires real delivery tracking.
- **Allergy-related complaints:** Number or rate of complaints associated with allergens or food reactions. Requires real customer and product-safety data.

### Business Metrics

- **Average Order Value (AOV):** Average value of orders.
- **Repeat Purchase Rate:** Percentage of customers who place more than one order.
- **Customer Acquisition Cost (CAC):** Cost of acquiring a customer.
- **CAC Payback:** Time required to recover customer acquisition cost.

The current dashboard displays demo order count, AOV, GMV, average plan duration and funnel activity. The remaining metrics are future measurement goals.

## 8. Validation Plan

| Experiment | What We Want to Learn |
|---|---|
| Interview 10–15 dog owners | Understand current feeding habits, food preferences, spending and problems with existing dog-food options |
| Survey 50+ dog owners | Identify demand for fresh dog meals, preferred proteins, pricing expectations and purchase frequency |
| Landing page with a waitlist | Measure initial interest in Pawfect Bowl and understand how many visitors are willing to share their details for future updates |
| Prototype usability testing with 5–10 dog owners | Evaluate whether users can complete the dog profile, select a meal, customise it, understand pricing and complete checkout without confusion |
| Small pilot with 5–10 dogs | Assess customer satisfaction, meal acceptance, delivery experience and operational feasibility before considering a wider launch |

**Note:** These are proposed validation experiments, not completed research. Any real-food pilot should happen only after recipes, nutritional adequacy, allergens, storage and food handling have been reviewed by qualified pet-nutrition professionals.

## 9. Risks

| Risk | Potential Impact | Mitigation |
|---|---|---|
| Nutritional imbalance | Meals may not meet a dog's nutritional requirements | Get recipes and portion recommendations reviewed by qualified veterinary nutrition professionals |
| Food allergies and sensitivities | Ingredients may cause allergic reactions or digestive issues | Clearly display ingredients and develop allergy-aware filtering only after professional review |
| Food storage and cold-chain logistics | Improper storage or delivery may affect food freshness and safety | Define appropriate packaging, storage, temperature control and delivery processes |
| Customer acquisition cost | High marketing costs may make customer acquisition unprofitable | Test acquisition channels and monitor CAC and repeat-purchase behaviour |
| Regulatory and food-safety requirements | Failure to meet applicable requirements may create legal, safety or reputational risks | Identify applicable Indian requirements and obtain expert guidance before commercial operations |
| Customer trust and adoption | Customers may hesitate to switch from existing dog-food brands | Provide transparent ingredient information, clear pricing and evidence-backed product claims |
| Delivery delays and inconsistent quality | Poor delivery experiences may reduce customer satisfaction and repeat purchases | Start with a limited delivery area, establish quality checks and monitor delivery performance |

These are potential risks identified during product planning. They need to be validated and addressed before launching a commercial service.

## 10. Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | HTML | Structures the customer-facing website |
| Styling | CSS | Handles layout, visual styling and responsive presentation |
| Frontend Logic | Vanilla JavaScript | Manages user interactions, customer journey and API requests |
| Backend | Node.js | Runs server-side application logic |
| Backend Framework | Express.js | Handles API routes and serves frontend files |
| Database | SQLite | Stores customers, dogs, meals, add-ons, orders and analytics events |
| Database Library | better-sqlite3 | Connects the Node.js application to SQLite |
| Development Environment | GitHub Codespaces | Provides a cloud-based development environment |

## 11. Project Structure

```text
pawfect-bowl/
│
├── .devcontainer
│
├── public/
│   ├── index.html
│   └── metrics.html
│
├── README.md
├── package.json
├── schema.sql
└── server.js
```

**File Responsibilities:**

| File | Responsibility |
|---|---|
| `public/index.html` | Customer-facing website, dog profile, meal selection, customisation, checkout and order confirmation |
| `public/metrics.html` | PM dashboard showing funnel activity and key metrics |
| `server.js` | Express server, API endpoints, calorie estimates, pricing calculations, order creation and simulated order tracking |
| `schema.sql` | Database schema, relationships and sample meal and add-on data |
| `package.json` | Project configuration, dependencies and start command |
| `.devcontainer` | GitHub Codespaces configuration, Node.js environment and application startup |
| `README.md` | Project overview, product decisions, documentation and setup instructions |

The SQLite database file (`pawfect.db`) is created automatically when the backend starts.

## 12. Run It Locally

**Prerequisites:**
- Node.js 20 or newer (the configured Codespaces environment uses Node.js 20).
- npm.

**Steps:**

```bash
cd pawfect-bowl/pawfect-bowl
npm install
npm start
```

Open the following URL in your browser:

```text
http://localhost:3000
```

To access the PM dashboard:

```text
http://localhost:3000/metrics.html
```

**GitHub Codespaces:**

1. Open the repository in GitHub Codespaces.
2. Wait for dependencies to install and the application to start.
3. Open the Ports tab.
4. Use the forwarded port 3000 to open Pawfect Bowl.

The application is available only while the server or Codespace is running.

---

**Project Note:** Pawfect Bowl is a product concept and working prototype created to demonstrate product thinking, customer journey design, personalisation logic, pricing decisions, backend integration and product analytics. It has not been commercially launched or validated with real customers.
