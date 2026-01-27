🧠 Conceptual model

- Intent A — “Things I usually buy”

👉 Persistent, user preference

👉 Weekly / recurring shopping

👉 Like milk, eggs, bread, oil


- Intent B — “Things I need for THIS cooking session”

👉 Temporary, task-based

👉 Exists only while cooking

👉 Can be cleared after


These should never be mixed internally.

#### 1️⃣ Pantry / Staples (persistent)

- Characteristics
- Stored
- User-managed
- Not auto-cleared
- Used as virtual fridge extension

#### 2️⃣ Fridge (inventory)

What you already have right now.

Used for:

- Matching recipes
- MissingIngredients
- Shopping list subtraction

#### 3️⃣ Cook-Now List (temporary)

Characteristics

- NOT permanent
- Recipe-driven
- Cleared manually or automatically

This is basically:

“Shopping list for this cooking”

### 🧮 How calculations should work

**Effective inventory = Fridge + Pantry**

When checking recipes:
```
Available = fridge ∪ pantry
```

So:

- Salt never blocks a recipe
- Oil doesn’t appear in missing list

✔️ This instantly improves UX.

🛒 Shopping lists: two types
🧺 A) Weekly shopping list

Based on:

- Pantry (what user wants to keep stocked)
- Optional meal plan

This is user-driven, not recipe-driven.

Example:
```
{
  "items": [
    { "name": "milk", "quantity": 2, "unit": "l" },
    { "name": "eggs", "quantity": 12, "unit": "pcs" }
  ]
}
```
Stored?
👉 Yes (like favorites)

🍳 B) Cook-now shopping list

Derived from:

- Selected recipes
- Effective inventory (fridge + pantry)

This is computed, not stored.

Example:
```
{
  "items": [
    { "name": "spinach", "quantity": 1, "unit": "cup" }
  ]
}
```

Stored?
👉 ❌ No

### 🧪 UX examples (how it feels)
#### Scenario 1

User searches recipes → sees no “salt missing”
💡 Because pantry contains salt

#### Scenario 2

User clicks “Cook this”

- Frontend sends recipe ID
- Backend returns cook-now shopping list
- User goes shopping
- ser cooks
- List disappears

#### Scenario 3

User opens “Weekly shopping”

- Milk, eggs, bread always there
- User edits manually
