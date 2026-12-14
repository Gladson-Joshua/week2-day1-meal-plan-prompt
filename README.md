# 7-Day South Indian Vegetarian Meal Plan Prompt

This is a reusable prompt for my Week 2 · Day 1 assignment. It produces a 7-day vegetarian South Indian meal plan for someone working towards weight loss. The plan comes out as one table with the columns Day | Meal | Dish | Portion: 7 days × Breakfast, Lunch, Snack and Dinner, which is 28 rows.

> This is a prompt-writing exercise. What the model produces is a draft to think about, not dietary advice. A real plan belongs with a qualified dietitian.

## Files
| File | What it is |
|---|---|
| [meal_plan_prompt.md](meal_plan_prompt.md) | **The prompt** (final version) |
| [CHANGES.md](CHANGES.md) | What I changed after the first run, and why |
| [runs/prompt_v1_first_draft.md](runs/prompt_v1_first_draft.md) | My first draft of the prompt |
| [runs/run0_first_draft.md](runs/run0_first_draft.md) | First-draft output, which I used to find the gaps |
| [runs/run1_sedentary.md](runs/run1_sedentary.md) | Final prompt, FOR block A |
| [runs/run2_active_nut_allergy.md](runs/run2_active_nut_allergy.md) | Final prompt, FOR block B (only the FOR block changed) |
| [screenshots/](screenshots/) | Screenshots of the two runs |

## How it is built
| Block | Job |
|---|---|
| `# FOR` | **The only part you edit**: age, activity level, allergies, dislikes, region, cooking time, household, season |
| `# ROLE` | Who the AI writes as: a South Indian home-cooking nutrition planner, not a doctor |
| `# CONSTRAINTS` | The rules: vegetarian, real regional dishes, local seasonal produce, protein and vegetables at every meal, concrete portions sized to the person, no extreme restriction, allergy-safe, fits the weekday cooking time, variety |
| `# PLAN` | 7 days × 4 meals, exactly 28 rows |
| `# FORMAT` | One fixed table with the day on every row, plus a calorie line, up to 3 notes and a disclaimer |
| `# AVOID` | Banned North Indian and Western "health food" dishes, imported fruit, deep-fried food on weekdays, vague entries |
| `# SELF-CHECK` | A checklist the model runs before answering |

## The two runs (only the FOR block changed)
| | FOR block A ([run 1](runs/run1_sedentary.md)) | FOR block B ([run 2](runs/run2_active_nut_allergy.md)) |
|---|---|---|
| Person | 32 F, 160 cm / 72 kg | 28 M, 175 cm / 88 kg |
| Activity | Sedentary desk job | Gym 4 times a week |
| Allergies | None | **Peanut and tree nuts** |
| Dislikes | Bitter gourd | Brinjal |
| Region | Tamil Nadu | Karnataka |
| Cooking | 20 min, family of 4 | 15 min, lives alone |

Both runs gave the same structure: 28 rows, meals in the same order, no banned dishes, 7 different snacks, and no allergens or disliked foods. What changed was the dishes and the portions. The rice was 1 cup at lunch and ¾ cup at dinner for A, and 1.5 cups at lunch for B.

FOR block B, which you can paste over the FOR block to reproduce run 2:
```
# FOR (edit only this block)
- Age: 28
- Sex: Male
- Height / weight: 175 cm / 88 kg
- Goal: gradual weight loss (about 0.5 kg per week) while keeping muscle
- Activity level: moderately active (gym 4 times a week, 45 minutes)
- Allergies: peanut and tree nuts (groundnut, cashew, almond)
- Dislikes: brinjal
- Region: Karnataka
- Weekday cooking time: 15 minutes per meal
- Eats with: lives alone (cooks for one)
- Season / month: December
- Budget: moderate
- Staple preference: mostly millets (ragi, jowar), rice at lunch
```

## Screenshots
Two runs of the same prompt in the terminal with `ollama run gemma4:e2b`:

**Run 1**

![Run 1](screenshots/7%20Day%20Meal%20Plan.png)

**Run 2**

![Run 2](screenshots/7%20Day%20Meal%20Plan_Updated.png)

## How to run it
The prompt works in any AI chat tool: paste the whole file in. I ran it locally with [Ollama](https://ollama.com) and `gemma4:e2b` on a laptop with a 6 GB RTX 3050. Each run took about 20 seconds.

```powershell
ollama pull gemma4:e2b
Get-Content meal_plan_prompt.md -Raw | ollama run gemma4:e2b
```

## Known limits
`gemma4:e2b` is a small model, and it still slips occasionally. For example, run 2 has one meal with rice plus lemon rice, and its calorie estimate is on the low side for an active person. A larger model follows the CONSTRAINTS and SELF-CHECK blocks more strictly.
