### 📌 Fridge API Documentation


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