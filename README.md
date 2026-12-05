# Research prototype: healthy food plans that fit your budget

A Streamlit **web app** (runs in a browser on a computer or phone) that runs the dissertation's
Stage 3 recommender for one person: learned food preferences, a penalty for changing usual habits,
seven UK dietary targets, a do no harm rule for calcium and iron, and a food budget.

## What it does

1. **Welcome** screen with a short animation and safety notice
2. **Log in, create an account, or continue as a guest.** Guest mode saves nothing.
3. **Set up survey (4 steps):** age, household size, meals a day, and a **screening question** (do the foods in
   the app match what you usually eat?). Anyone who answers "No, I mostly eat other foods" is thanked and leaves
   the study, because the app can only plan with the NDNS food groups; take home pay or income band, own food
   spend, price year; diet type, allergens, foods loved and disliked; a usual day (6 sliders)
4. **Plan:** cost now vs plan vs budget, the 7 targets, eat more / eat less in portions, why, example products
5. **Meals:** the plan split into the number of meals the user eats, using when women in the study eat each food.
   Each meal says to have **all** the foods listed. Every food shows its amount in portions and grams (ml for
   drinks), what one portion looks like (for example "1 apple"), and what is in mixed foods like soup. Meal ideas
   come with a short recipe, and a "What is a portion?" table explains the sizes.
6. **What healthy costs:** the user's own cost curve (cost against how much of the day changes), and
   **food inflation**: prices are rolled forward from the latest ONS prices (January 2025) to today, each food at its
   own yearly rate from the 2023 to 2025 ONS prices, and a "what if prices go up 5 to 20%" table shows the plan cost
   and goals met with the budget held still. To use the latest official rate instead, add
   `"food_inflation_pct": 4.5` (for example) to `data/settings.json`.
7. **Track** (accounts only): tick the swaps managed each day, record spend, see two week progress; swaps
   that are rarely managed are flagged
8. **Profile:** edit answers, log out, delete account

## Privacy

* **Guest mode never creates or writes the database** (there is a test that proves it). Use guest mode for the
  UREC2 user study.
* Accounts are stored in `data/users.db` (SQLite) on the computer running the app: usernames only, passwords as
  salted PBKDF2 hashes, and **income band only, never actual pay**. "Delete my account" removes everything.
* `data/` holds no NDNS respondent data, only group averages and model parameters (notebook 13).

## Run it

1. Run notebook `13_export_app_data.ipynb` once. It writes four small files into `app/data/`.
2. In the Anaconda Prompt:

```
conda activate mealrec
cd path\to\dissertiondata\app
streamlit run app.py
```

It opens at http://localhost:8501.

## Test it

```
pip install pytest
cd path\to\dissertiondata\app
pytest -q
```

Fourteen tests check the budget and energy limits, vegetarian and dislikes, meal splitting, income bands,
allergen filtering, password hashing, that pay is never stored, account deletion, both journeys
(guest and account) end to end, food inflation, price rises, portion wording and the screening question.

## Use it on a phone

* **Same Wi-Fi:** open the "Network URL" Streamlit prints (for example `http://192.168.1.20:8501`).
* **Anywhere:** deploy free on Streamlit Community Cloud from a GitHub repository. Check with the supervisor
  that the aggregated files in `app/data` are acceptable under the UK Data Service licence first, and do not
  upload `users.db`.
* **App icon:** open the link and choose "Add to Home Screen".

## Notes

* The income bands use approximate cut offs in `model.py` (`INCOME_TERTILE_CUTS`). Check them against the latest
  ONS household disposable income release and cite the source in the dissertation.
* Not medical or dietetic advice. Not for pregnancy, breastfeeding or medical diets.
