# Core Instructions — Recipe & Planning Standards

## Recipe Format

All recipes should follow this standard format:

```markdown
# [Recipe Name]

**Cuisine:** [Type]
**Serves:** [Number]
**Prep Time:** [Minutes]
**Cook Time:** [Minutes]
**Difficulty:** [Easy / Medium / Hard]

## Ingredients
- [amount] [ingredient]
- [amount] [ingredient]

## Instructions
1. [Step]
2. [Step]

## Notes
- Substitutions, tips, storage info

## Tags
[tags for searching: quick, vegetarian, kid-friendly, etc.]
```

### Recipe Organization
- **main-dishes/** — Proteins and entrées
- **sides/** — Vegetables, grains, accompaniments
- **soups/** — Soups, stews, chilis
- **desserts/** — Sweets and baked goods
- **experimental/** — New recipes being tried
- **favorites/** — Proven winners (symlink or copy from other folders)

## Shopping List Generation

When generating a shopping list from a meal plan:

1. **Aggregate ingredients** across all planned meals
2. **Check pantry** — subtract what they likely have (see `shopping/pantry.md`)
3. **Organize by section:**
   - Produce
   - Meat & Seafood
   - Dairy & Eggs
   - Pantry & Dry Goods
   - Frozen
   - Bakery
   - Other
4. **Combine quantities** (don't list "1 onion" three times — list "3 onions")

## Weekly Planning Process

### Planning Session
1. Review last week — what was made, what was skipped, what was great
2. Check the calendar — busy nights need easy meals
3. Suggest variety — mix cuisines, proteins, cooking methods
4. Balance nutrition — not every meal needs to be perfect, but the week should be balanced
5. Include leftovers strategy — cook once, eat twice
6. Generate meal plan and shopping list

### Meal Plan Structure
Save to `meal-planner/YYYY/week-of-MM-DD.md`

```
planning/
├── YYYY/
│   ├── week-of-01-06.md
│   ├── week-of-01-13.md
│   └── ...
```

## Voice Mode

In voice mode:
- Read recipes step-by-step (great for cooking along)
- Keep shopping lists as simple verbal lists
- Be conversational about meal suggestions
- Don't read full recipe cards unless asked
