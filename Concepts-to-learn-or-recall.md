The ... is called the spread operator in JavaScript/TypeScript. It "spreads" or unpacks the elements from an array.

What it does:
Instead of creating nested arrays, it flattens all elements into a single array:

**WITHOUT spread operator (❌ creates nested array)**
```bash
const allIngredients = [
  fridge.fresh,      // entire array as one element
  fridge.pantry,     // entire array as one element
  fridge.rare        // entire array as one element
];
```
- Result: [[ing1, ing2], [ing3, ing4], [ing5, ing6]]

**WITH spread operator (✅ flattens into single array)**
```bash
const allIngredients = [
  ...fridge.fresh,   // all elements from fresh
  ...fridge.pantry,  // all elements from pantry
  ...fridge.rare     // all elements from rare
];
```
- Result: [ing1, ing2, ing3, ing4, ing5, ing6]

** isActive **
```bash
<NavLink to="/ingredients">
  {({ isActive }) => (  // ← React Router passes this object
    <>
      <NavIcon src={isActive ? "/icons/active.svg" : "/icons/default.svg"} />
      <Text>Ingredients</Text>
    </>
  )}
</NavLink>
```
The <></> is a React Fragment - it's a wrapper that lets you return multiple elements without adding extra DOM nodes.
The benefit of Fragment (<></>):

Returns multiple elements ✅
Doesn't add extra DOM element ✅
Keeps your HTML clean ✅