## 📚 Recipes
```
GET /recipes
```

Response
```
Status: 200 OK
```
```
[
  {
    "id": 1,
    "name": "Recipe Name",
    "mealType": "breakfast",
    "mainType": "pancakes",
    "country": "USA",
    "dietType": ["vegetarian"],
    "restrictions": ["gluten-free"],
    "ingredients": [
      { "name": "flour", "quantity": 1, "unit": "cup" }
    ],
    "steps": ["Mix", "Cook"],
    "description": "..."
  },
  ...
]
```
Error
```
{
  "error": "failed to load recipes"
}
```
🧪 Curl Test
```
curl -X GET http://localhost:8080/recipes
```
## 📌 Fridge API Documentation

Endpoint | Action | Request | Response
-- | -- | -- | --
/fridge/add | add position | section + ingredient | 200 / 400
/fridge/remove | delete position | section + name | 200 / 400
/fridge/increase | increase qty | section + name + qty | 200 / 400
/fridge/decrease | decrease qty | section + name + qty | 200 / 400



✅ 1. Add Position

Add a new ingredient position (can be quantity 0)
```
POST /fridge/add
```
Request
```
{
  "section": "fresh",
  "ingredient": {
    "name": "egg",
    "quantity": 0,
    "unit": "pcs"
  }
}
```
Response
```
200 OK → position added
```
```
400 Bad Request → ingredient already exists
```
Curl test
```
curl -X POST http://localhost:8080/fridge/add \
  -H "Content-Type: application/json" \
  -d '{
    "section": "fresh",
    "ingredient": {
      "name": "egg",
      "quantity": 0,
      "unit": "pcs"
    }
  }'
```

### ✅ 2. Delete Position

Delete an ingredient position completely
```
POST /fridge/remove
```
Request
```
{
  "section": "fresh",
  "name": "egg"
}
```
Response
```
200 OK → position removed
```
```
400 Bad Request → ingredient not found
```
Curl test
```
curl -X POST http://localhost:8080/fridge/remove \
  -H "Content-Type: application/json" \
  -d '{
    "section": "fresh",
    "name": "egg"
  }'
```
### ✅ 3. Increase Quantity

Increase amount of ingredient
```
POST /fridge/increase
```
Request
```
{
  "section": "fresh",
  "name": "egg",
  "quantity": 2
}
```
Response
```
200 OK → quantity increased
```
```
400 Bad Request → ingredient not found
```
Curl test
```
curl -X POST http://localhost:8080/fridge/increase \
  -H "Content-Type: application/json" \
  -d '{
    "section": "fresh",
    "name": "egg",
    "quantity": 2
  }'
```
### ✅ 4. Decrease Quantity

Decrease amount of ingredient (minimum 0)
```
POST /fridge/decrease
```
Request
```
{
  "section": "fresh",
  "name": "egg",
  "quantity": 1
}
```
Response
```
200 OK → quantity decreased
```
```
400 Bad Request → ingredient not found
```
Curl test
```
curl -X POST http://localhost:8080/fridge/decrease \
  -H "Content-Type: application/json" \
  -d '{
    "section": "fresh",
    "name": "egg",
    "quantity": 1
  }'
```


## 🔍 Search API Documentation (with fridge behavior)
```
POST /search
```

#### If fridge is provided

✅ Server uses the provided fridge only
❌ Does NOT read from stored fridge file
✔️ This allows temporary fridge simulation (example: “I want to cook with these ingredients only”)

Request Body
```
{
  "fridge": {
    "fresh": [
      {"name": "egg", "quantity": 6, "unit": "pcs"},
      {"name": "milk", "quantity": 1, "unit": "l"}
    ],
    "pantry": [
      {"name": "rice", "quantity": 1, "unit": "kg"}
    ],
    "rare": []
  },
  "settings": {
    "query": "pancake",
    "mealType": "breakfast",
    "dietType": ["vegetarian"]
  }
}
```

✅ Server uses the provided fridge only
❌ Does NOT read from stored fridge file
✔️ This allows temporary fridge simulation (example: “I want to cook with these ingredients only”)

Response
```
[
  {
    "Recipe": { ... },
    "MatchScore": 0.33,
    "FinalScore": 0.53,
    "MissingIngredients": [
      {"name": "flour", "quantity": 1, "unit": "cup"}
    ],
    "IsFavorite": false
  }
]
```

#### If fridge is missing

✅ Server loads saved fridge from file

```
{
  "settings": {
    "query": "pancake"
  }
}
```

Response
```
[
  {
    "Recipe": { ... },
    "MatchScore": 0.33,
    "FinalScore": 0.53,
    "MissingIngredients": [
      {"name": "flour", "quantity": 1, "unit": "cup"}
    ],
    "IsFavorite": false
  }
]
```
🧪 Curl Tests
✅ With fridge (temporary)
curl -X POST http://localhost:8080/search \
  -H "Content-Type: application/json" \
  -d '{
    "fridge": {
      "fresh": [{"name":"egg","quantity":6,"unit":"pcs"}],
      "pantry": [],
      "rare": []
    },
    "settings": {"query": "omelette"}
  }'

✅ Without fridge (uses stored file)
curl -X POST http://localhost:8080/search \
  -H "Content-Type: application/json" \
  -d '{
    "settings": {"query": "omelette"}
  }'

## ⭐ Favorites API Documentation (No image)

### Add Favorite
```
POST /favorites/add
```
Request Body
```
{
  "id": 24,
  "name": "Vegetarian Veggie Omelette"
}
```
Curl
```
curl -X POST http://localhost:8080/favorites/add \
  -H "Content-Type: application/json" \
  -d '{
    "id": 24,
    "name": "Vegetarian Veggie Omelette"
  }'
```
### Remove Favorite
```
POST /favorites/remove
```
Request Body
```
{
  "id": 24
}
```
Curl
```
curl -X POST http://localhost:8080/favorites/remove \
  -H "Content-Type: application/json" \
  -d '{"id": 24}'
```

✅ 3) List Favorites
```
GET /favorites
```
Curl
```
curl -X GET http://localhost:8080/favorites
```

## 🛍️ Shopping list

✅ 1) Check Missing Ingredients
```
POST /cook/check
```
Request
```
{
  "recipeId": 24,
}
```
Response
```
{
  "recipeId": 24,
  "missing": [
    {"name": "bell pepper", "quantity": 1, "unit": "pcs"},
    {"name": "spinach", "quantity": 1, "unit": "cup"}
  ],
  "hasAll": false
}
```
✅ 2) Add Missing to Shopping List
```
POST /shopping/add
```
Request
```
{
  "recipeId": 24,
  "fridge": { ...optional... }
}

Response
{
  "status": "ok",
  "added": [
    {"name": "bell pepper", "quantity": 1, "unit": "pcs"},
    {"name": "spinach", "quantity": 1, "unit": "cup"}
  ]
}

✅ 3) Create Shopping List from multiple recipes
```
POST /shopping/create
```
Request
```
{
  "recipeIds": [24, 31, 115],
}
```
Response
{
  "list": [
    {"name":"bell pepper","quantity":1,"unit":"pcs"},
    {"name":"spinach","quantity":1,"unit":"cup"},
    {"name":"flour","quantity":1,"unit":"cup"}
  ]
}

### ✅ “Cook now”

When user cooks:

- Decrease ingredients from fridge automatically
- Update fridge file

```
POST /cook/start
```

🧩 Final UX (User-Friendly)

**Click Cook** - Backend returns missing ingredients

User chooses:

- “I already have it” → start cooking
- “Add to shopping list” → save missing ingredients

### ✅ “Order delivery" or "Send shopping list" 

- Increase ingredients in fridge automatically
- Update fridge file

```
POST /cook/buy
```
```
POST /shopping/create
```
```
curl -X POST http://localhost:8080/shopping/create \
  -H "Content-Type: application/json" \
  -d '{
    "items": [
      { "name": "tomato", "quantity": 3, "unit": "pcs" },
      { "name": "rice", "quantity": 1, "unit": "kg" }
    ]
  }'
```

POST /shopping/add
POST /shopping/remove

```
GET /list
```

```
POST /shopping/clear
```
```
curl -X POST http://localhost:8080/shopping/clear
```