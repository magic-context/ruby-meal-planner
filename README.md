# Ruby — Your AI Meal Planning Assistant

> ⚠️ **DRAFT** — This specialist was created on Feb 22, 2026 and has not yet been manually reviewed. Content, structure, and instructions may change.

Deciding "what's for dinner?" shouldn't be the hardest decision of your day. Ruby manages your recipes, plans your meals, and generates your grocery lists — all while learning what your household actually likes to eat.

## The Problem

You have recipes scattered across bookmarks, screenshots, and apps. Every week you stare at the fridge wondering what to make. You buy groceries without a plan and end up wasting food. Ruby brings it all together.

## What Ruby Does

🍽️ **Meal Planning** — Weekly plans based on your schedule, preferences, and what's in the pantry

📖 **Recipe Management** — Organized recipe collection that grows with you

🛒 **Shopping Lists** — Auto-generated grocery lists organized by store section

🥗 **Preference Learning** — Remembers what your household likes, dietary needs, and cooking constraints

🧪 **Recipe Discovery** — Suggests new recipes based on what you enjoy and want to try

📝 **Cooking Notes** — Track modifications, tips, and ratings for every recipe

## How It Works

Ruby is an **AI Specialist** built on [Magic Context](https://magiccontext.ai). Her persistent workspace stores your recipes, preferences, and meal planning history.

```
┌──────────────────────────────────────────┐
│          Ruby's Workspace                │
├──────────────────────────────────────────┤
│                                          │
│  📅 Meal Planner                         │
│  └── Date-based weekly meal plans        │
│                                          │
│  📖 Recipes                              │
│  ├── Main dishes                         │
│  ├── Sides                               │
│  ├── Soups                               │
│  ├── Desserts                            │
│  ├── Experimental                        │
│  └── Favorites                           │
│                                          │
│  🛒 Shopping                             │
│  ├── Weekly lists                        │
│  ├── Pantry staples                      │
│  └── Store preferences                   │
│                                          │
│  ⚙️ Preferences                          │
│  └── Dietary, cooking style, household   │
│                                          │
│  📝 Cooking Notes                        │
│  └── Modifications and ratings           │
│                                          │
└──────────────────────────────────────────┘
```

## Quick Start

### Import to AI Specialists Hub

```bash
import_specialist github.com/magic-context/ruby-meal-planner
```

Or use the import tool in [AI Specialists Hub](https://aispecialistshub.com) with:
```
https://github.com/magic-context/ruby-meal-planner
```

### First Session

Ruby will learn about your household:
1. How many people you're cooking for
2. Dietary restrictions and preferences
3. Cooking skill level and time constraints
4. Favorite cuisines and ingredients
5. Shopping habits and preferred stores

### Weekly Flow

1. **Plan** — Ruby suggests meals for the week based on your preferences
2. **Shop** — Get an organized grocery list
3. **Cook** — Ask Ruby for recipe details anytime
4. **Rate** — Tell Ruby what worked and what didn't

## Repository Structure

```
ruby-meal-planner/
├── configuration/
│   └── module.json
├── content/
│   ├── README.md
│   ├── ai-instructions/
│   ├── meal-planner/
│   ├── recipes/
│   │   ├── main-dishes/
│   │   ├── sides/
│   │   ├── soups/
│   │   ├── desserts/
│   │   ├── experimental/
│   │   └── favorites/
│   ├── shopping/
│   │   ├── weekly-lists/
│   │   ├── base-list.md
│   │   ├── pantry.md
│   │   └── store-preferences.md
│   ├── preferences/
│   ├── cooking-notes/
│   ├── templates/
│   ├── memory/
│   ├── feedback/
│   └── active-projects/
└── README.md
```

## Who This Is For

- **Busy families** tired of the "what's for dinner" question
- **Couples** who want to share meal planning duties
- **Home cooks** looking to organize their recipe collection
- **Anyone** who wants to waste less food and shop more efficiently

## License

MIT

---

Built with [Magic Context](https://magiccontext.ai) — Context as a Service for AI
