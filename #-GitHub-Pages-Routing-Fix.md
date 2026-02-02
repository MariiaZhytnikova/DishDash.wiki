# GitHub Pages Routing Fix

## Problem

When deploying a React SPA (Single Page Application) with client-side routing to GitHub Pages, direct URL access or page reloads result in **404 errors**.

### Root Cause
- GitHub Pages is a static file server
- URLs like `https://username.github.io/repository/shopping-list` look for a physical file at that path
- React Router handles routes client-side, so these files don't exist on the server
- GitHub Pages returns 404 for non-existent paths

### Observed Issues
1. **Production**: Accessing `https://mariiazhytnikova.github.io/shopping-list` → 404 error
2. **Local Dev**: Warning message "did you mean to visit /DishDash/shopping-list instead?"
3. Page reloads on any route except the root caused 404 errors

---

## Solution Options Evaluated

### Option 1: HashRouter ❌
```tsx
import { HashRouter } from "react-router-dom";

<HashRouter>
  {/* routes */}
</HashRouter>
```

**How it works:**
- Uses URL hash fragment: `yoursite.com/#/shopping-list`
- Hash portion never sent to server, handled client-side only

**Pros:**
- ✅ Zero server configuration needed
- ✅ Works on any static host
- ✅ No 404 issues ever

**Cons:**
- ❌ Ugly URLs with `#` symbols
- ❌ Not SEO-friendly (Google ignores hash fragments)
- ❌ Breaks semantic URLs
- ❌ Poor user experience
- ❌ Outdated approach for modern apps

**Verdict:** Not recommended for production applications

---

### Option 2: 404.html Redirect Script ✅
```html
<!-- 404.html -->
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <script type="text/javascript">
      var pathSegmentsToKeep = 1; // For /repository-name/
      var l = window.location;
      l.replace(
        l.protocol + '//' + l.hostname + (l.port ? ':' + l.port : '') +
        l.pathname.split('/').slice(0, 1 + pathSegmentsToKeep).join('/') + '/?/' +
        l.pathname.slice(1).split('/').slice(pathSegmentsToKeep).join('/').replace(/&/g, '~and~') +
        (l.search ? '&' + l.search.slice(1).replace(/&/g, '~and~') : '') +
        l.hash
      );
    </script>
  </head>
  <body></body>
</html>
```

```html
<!-- index.html -->
<script type="text/javascript">
  (function(l) {
    if (l.search[1] === '/' ) {
      var decoded = l.search.slice(1).split('&').map(function(s) { 
        return s.replace(/~and~/g, '&')
      }).join('?');
      window.history.replaceState(null, null,
          l.pathname.slice(0, -1) + decoded + l.hash
      );
    }
  }(window.location))
</script>
```

**How it works:**
1. GitHub Pages serves 404.html for missing routes
2. 404.html redirects to index.html with path encoded in query string
3. index.html script decodes path and restores clean URL via `history.replaceState`

**Pros:**
- ✅ Clean URLs in address bar
- ✅ Works with BrowserRouter
- ✅ Minimal overhead (one redirect on direct access)
- ✅ Industry-standard solution for GitHub Pages SPAs

**Cons:**
- ⚠️ Requires two files (404.html + index.html script)
- ⚠️ Small SEO impact (initial 404 status code, then JS redirect)

**Verdict:** Recommended for GitHub Pages SPAs

---

### Option 3: Hardcoded basename ⚠️
```tsx
import { BrowserRouter } from "react-router-dom";

<BrowserRouter basename="/DishDash">
  {/* routes */}
</BrowserRouter>
```

```ts
// vite.config.ts
export default defineConfig({
  base: "/DishDash/"
});
```

**How it works:**
- Sets base path for all routes
- Routes become relative to `/DishDash/`

**Pros:**
- ✅ Simple to understand
- ✅ Required for GitHub Pages repositories

**Cons:**
- ❌ Hardcoded values duplicated in two places
- ❌ Dev environment shows confusing warnings
- ❌ Different behavior between dev and production
- ❌ Not DRY (Don't Repeat Yourself)

**Verdict:** Functional but not optimal

---

### Option 4: Dynamic basename with environment variable ✅✅ **CHOSEN**
```tsx
// main.tsx
import { BrowserRouter } from "react-router-dom";

<BrowserRouter basename={import.meta.env.BASE_URL}>
  {/* routes */}
</BrowserRouter>
```

```ts
// vite.config.ts
export default defineConfig(({ mode }) => ({
  base: mode === "production" ? "/DishDash/" : "/"
}));
```

**How it works:**
- Vite automatically injects `base` config into `import.meta.env.BASE_URL`
- Conditional base: `/DishDash/` in production, `/` in development
- Single source of truth for base path

**Pros:**
- ✅ Clean dev URLs: `localhost:5173/shopping-list`
- ✅ Correct prod URLs: `github.io/DishDash/shopping-list`
- ✅ DRY principle (configure once in vite.config.ts)
- ✅ No warnings in development
- ✅ Environment-aware configuration

**Cons:**
- None

**Verdict:** **BEST PRACTICE** ⭐

---

## Final Implementation

### 1. Vite Configuration
```ts
// vite.config.ts
export default defineConfig(({ mode }) => ({
  base: mode === "production" ? "/DishDash/" : "/",
  plugins: [react()],
  // ... other config
}));
```

### 2. Router Configuration
```tsx
// main.tsx
<BrowserRouter basename={import.meta.env.BASE_URL}>
  <App />
</BrowserRouter>
```

### 3. GitHub Pages SPA Redirect
- Created `/public/404.html` with redirect script
- Added SPA redirect handler to `/index.html`

---

## Why This Solution?

| Requirement | HashRouter | Hardcoded | Dynamic + 404.html |
|------------|-----------|-----------|-------------------|
| Clean URLs | ❌ | ✅ | ✅ |
| SEO-friendly | ❌ | ✅ | ✅ |
| Clean dev experience | ✅ | ❌ | ✅ |
| DRY principle | ✅ | ❌ | ✅ |
| Works on GitHub Pages | ✅ | ⚠️ | ✅ |
| No 404 errors | ✅ | ❌ | ✅ |
| Modern best practice | ❌ | ⚠️ | ✅ |

**Score:** Dynamic basename + 404.html = **7/7** ✅

---

## Testing

### Local Development
```bash
npm run dev
# Visit: http://localhost:5173/shopping-list
# Should work without /DishDash/ prefix
```

### Production Build
```bash
npm run build
# Check dist/index.html and dist/404.html exist
```

### Production Deployment
```bash
npm run deploy
# Visit: https://mariiazhytnikova.github.io/DishDash/shopping-list
# Reload page - should work without 404
```

---

## References

- [SPA GitHub Pages](https://github.com/rafgraph/spa-github-pages) - 404.html redirect pattern
- [Vite Base URL](https://vitejs.dev/config/shared-options.html#base) - Base configuration
- [React Router BrowserRouter](https://reactrouter.com/en/main/router-components/browser-router) - basename prop

---

## Troubleshooting

### Issue: Still getting 404 after deploy
**Solution:** Ensure 404.html is in the `dist/` folder after build, check that it's deployed to gh-pages branch

### Issue: Routes work on homepage but not other pages
**Solution:** Verify basename matches the Vite base config exactly (including trailing slash)

### Issue: Dev server shows "did you mean /DishDash/..."
**Solution:** Use conditional base: `mode === "production" ? "/DishDash/" : "/"`
