# Saknly AI

## Smarter Living. Stronger Communities.

**Saknly AI** is an AI-powered community companion designed to help people living alone eat healthier, connect with nearby people, and build stronger local communities.

---

## Challenge Chosen

This project addresses the community connection and social impact challenge by supporting people who live independently and may struggle with daily living, healthy eating, social connection, and meaningful community engagement.

---

## Specific Problem

People living alone often face small but repeated daily challenges:

- They do not know what to cook with the ingredients they have.
- They may rely too much on food delivery or unhealthy meals.
- They may need only one missing ingredient but end up buying more than necessary.
- They may want to go for a walk, study, or have coffee but do not have someone nearby to join them.
- Elderly residents living alone may want companionship, while students and young professionals may benefit from their life experience, cooking knowledge, and guidance.

These are not separate problems. They are connected by one main issue:

> Living alone should not mean living disconnected.

---

## Target Demographic

Saknly AI is designed for:

- University students living away from family
- Young professionals and bachelors living independently
- Elderly residents living alone
- Community members who want safe local connection

The first deployment target is university and residential communities in the UAE, where students, expatriates, young professionals, and elderly residents often live close to one another but may not meaningfully connect.

---

## Solution Overview

Saknly AI has three main modules:

---

## 1. Nourish

The Nourish module helps users eat better using what they already have.

### Features

- AI fridge or pantry scan
- Ingredient detection
- Healthy recipe suggestion
- Calories and nutrition breakdown
- Healthy nearby restaurant suggestions if the user cannot cook
- Missing ingredient request from nearby verified community members

### Example Flow

A student scans their fridge and the app detects:

- Eggs
- Rice
- Chicken
- Tomato

Saknly AI suggests a balanced chicken rice bowl with calories, protein, carbs, and fat. If the user is missing onion, the app can suggest requesting it from a nearby verified community member instead of buying a full pack.

If the user does not feel like cooking, the app recommends healthier nearby restaurant options based on their goal.

---

## 2. Connect

The Connect module helps users find safe nearby companionship for everyday activities.

### Features

- Walk buddy matching
- Study buddy matching
- Coffee buddy matching
- Sports buddy matching
- Nearby place suggestions
- Community Pulse for live local place information

### Community Pulse Includes

- Crowd level
- Shaded seating
- Bench availability
- Walking path availability
- Recent community updates

### Example Flow

A user wants to go for a walk after dinner. Saknly AI finds another nearby user who also wants to walk around the same time and suggests a nearby park with live community information such as shade level, crowd level, and bench availability.

---

## 3. Exchange

The Exchange module creates two-way community engagement between students, young professionals, and elderly residents.

### Students / Young Professionals Can Help With

- Technology support
- Phone setup
- Online forms
- Grocery help
- Language practice

### Elderly Residents Can Offer

- Cooking lessons
- Traditional recipes
- Life advice
- Career guidance
- Cultural knowledge

This is not charity. It is a two-way exchange where everyone gives something and everyone receives something.

---

## Community Impact

Saknly AI creates value by helping people:

- Eat healthier
- Reduce unnecessary grocery purchases
- Build safer local connections
- Reduce loneliness and isolation
- Encourage intergenerational learning
- Make better use of nearby public spaces
- Strengthen local community relationships

---

## Why This Matters in the UAE

The UAE has diverse communities with students, expatriates, young professionals, and elderly residents living in the same cities and residential areas. Many people live independently, away from extended family support.

Saknly AI supports the UAE's focus on community wellbeing by helping people connect locally, share resources responsibly, and support each other without pointing blame at any institution.

---

## Testable Claims

The project makes clear and testable claims:

1. A user can receive a balanced meal recommendation from limited ingredients.
2. A user can view nutrition information for a suggested meal.
3. A user can request a missing ingredient from a nearby verified community member.
4. A user can receive healthier nearby restaurant suggestions when they cannot cook.
5. A user can match with another person based on activity and time.
6. A user can view Community Pulse information for nearby places.
7. A student and elderly resident can be matched for a two-way community exchange.

These claims can be tested directly through the prototype demo flow.

---

## Feasibility

The current prototype uses simulated AI outputs to demonstrate the complete user journey.

A production version can realistically be built using:

- Gemini Vision API for ingredient scanning
- Firebase for user accounts, requests, and matching
- Google Maps API for nearby places and route suggestions
- Nutrition API or database for calories and macros
- Verified university or community accounts for safety

The project is feasible because it does not require expensive hardware. It can start as a web or mobile app and grow gradually through partnerships with universities, residential communities, and community centers.

---

## Scalability

Saknly AI can scale in phases:

1. University communities
2. Student housing and apartment buildings
3. Residential communities
4. Elderly community centers
5. Labour accommodations
6. Wider UAE communities
7. GCC expansion

The same system can be reused in different communities by changing the user groups, available places, and verification method.

---

## Technology Stack

### Current Prototype

- HTML
- CSS
- JavaScript

### Future Integrations

- Gemini Vision API
- Firebase Authentication
- Firebase Realtime Database or Firestore
- Google Maps API
- Nutrition API
- Push notifications
- Multilingual support

---

## System Architecture

```text
User
  |
  v
Saknly AI App
  |
  |-- Nourish
  |     |-- Ingredient Scan
  |     |-- Recipe Generation
  |     |-- Nutrition Breakdown
  |     |-- Ingredient Sharing
  |     |-- Healthy Restaurant Suggestions
  |
  |-- Connect
  |     |-- Activity Matching
  |     |-- Nearby Place Suggestions
  |     |-- Community Pulse
  |
  |-- Exchange
        |-- Student Support
        |-- Elder Knowledge Sharing
        |-- Community Sessions
```

Future backend:

```text
Frontend App
  |
  |-- Firebase
  |-- Google Maps API
  |-- Gemini Vision API
  |-- Nutrition Database
```

---

## How to Run the Project

No installation is required.

### Steps

1. Download or clone the repository.
2. Open `index.html` in any modern browser.
3. Use the welcome screen to select a role.
4. Click **Get Started**.
5. Explore the Nourish, Connect, and Exchange modules.

---

## Demo Flow

Use this flow during judging:

1. Open Saknly AI.
2. Select a role on the welcome screen.
3. Go to **Nourish**.
4. Generate a healthy recipe.
5. View the nutrition breakdown.
6. Try the healthy nearby restaurant suggestion.
7. Request a missing ingredient.
8. Go to **Connect**.
9. Choose a walking activity and view the match.
10. View Community Pulse for the park.
11. Go to **Exchange**.
12. Match a student and elderly resident for mutual support.

---

## Evidence and Validation

This prototype is based on real daily problems observed among people living alone:

- Students often struggle to decide what to cook.
- People living alone may buy more groceries than needed.
- Many people want safe companionship for simple activities like walking, studying, or coffee.
- Elderly residents and students can benefit from meaningful two-way interaction.

Suggested future validation:

- Survey 30+ students living alone.
- Interview elderly residents or caregivers.
- Measure willingness to share ingredients with verified community members.
- Track how many users prefer activity matching for walks or study sessions.
- Test how quickly users can complete the core demo flow.

---

## Screenshots

Recommended screenshots to include in the repository:

```text
screenshots/
1-Welcome.png
2-Home.png
3-Nourish.png
4-Recipe.png
5-Restaurant.png
6-Connect.png
7-Exchange.png
```

---

## Future Improvements

- Real login and verified profiles
- Real AI image scanning
- Firebase backend
- Google Maps integration
- In-app chat
- Safety reporting
- Multilingual Arabic/English support
- Elder-friendly voice navigation
- Push notifications
- Real community partnerships

---

## Repository Contents

```text
Saknly_AI_App/
│
├── index.html
├── README.md
├── LICENSE
├── screenshots/
└── demo.mp4
```

---

## License

This project is released under the MIT License.

---

## Final Statement

Saknly AI is not just a recipe app, a social app, or a volunteering app. It is a community living companion that helps people living alone eat better, connect safely, and build meaningful relationships in their local community.
