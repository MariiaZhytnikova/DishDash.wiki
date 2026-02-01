# Fix: Decimal Quantity Input (.5 vs 0.5)

## Problem
When adding items to the shopping list, users couldn't enter decimal quantities like `0.5`. 

### What Happened
- User typed: `0.5`
- Input displayed: `.5` (missing leading zero)
- Only showed `.5` instead of `0.5`

### Root Cause
The issue was caused by **type mismatch** between how quantity was stored and displayed:

```tsx
// ❌ BEFORE: Quantity stored as NUMBER
const [formData, setFormData] = useState({ 
  name: "", 
  quantity: 0,  // number
  unit: "pcs" 
});

// Display with falsy check
value={formData.quantity || ""}  // ❌ When quantity=0, shows empty!
```

**Why this failed:**
- `0` is a falsy value in JavaScript
- `0 || ""` evaluates to `""` (empty string)
- So the input field appeared empty even though it had value `0`
- When typing `0.5`, the `0` part wasn't visible, showing only `.5`

---

## Solution
Changed quantity to be stored as a **string** instead of a number:

```tsx
// ✅ AFTER: Quantity stored as STRING
const [formData, setFormData] = useState({ 
  name: "", 
  quantity: "",  // string - starts empty
  unit: "pcs" 
});

// Display directly without falsy check
value={formData.quantity}  // ✅ Shows exactly what user typed: "0.5"
```

### Key Changes

**1. State Initialization**
```typescript
// Before
quantity: 0

// After
quantity: ""
```

**2. Input Display**
```tsx
// Before
value={formData.quantity || ""}

// After
value={formData.quantity}
```

**3. Form Submission (Parse string to number)**
```typescript
// Before
await addToShopping([{
  quantity: formData.quantity,  // already a number
}]);

// After
if (!formData.quantity || isNaN(Number(formData.quantity))) {
  setError("Please enter a valid quantity");
  return;
}
await addToShopping([{
  quantity: Number(formData.quantity),  // convert string to number
}]);
```

**4. Form Reset**
```typescript
// Before
setFormData({ name: "", quantity: 0, unit: "pcs" });

// After
setFormData({ name: "", quantity: "", unit: "pcs" });
```

---

## How It Works Now

| Step | Before | After |
|------|--------|-------|
| User types | `0.5` | `0.5` |
| Stored in state | `0.5` (number) | `"0.5"` (string) |
| Displayed in input | `.5` ❌ | `0.5` ✅ |
| Submit validation | ─ | Checks if valid number |
| Sent to API | `0.5` (number) | `0.5` (number) |

---

## Result
✅ Users can now enter `0.5`, `1.5`, `2.25`, etc.  
✅ Leading zeros display correctly  
✅ Backend still receives proper decimal numbers  
✅ Validation ensures only valid numbers are accepted

---

## Pattern Applied
This same pattern was later applied to `AddIngredientModal.tsx` for consistency.
