# Advanced React Hooks Playground

Day 2 learning project by Akshaya Lakshmi. Four interactive React 18 demonstrations with a responsive layout and persistent light/dark theme.

| Hook | Demonstration |
| --- | --- |
| useMemo | Filter products and cache derived totals |
| useCallback | Compare stable and ordinary function references passed to a memoized child |
| useReducer | Shopping cart with ADD, REMOVE and RESET actions |
| Custom Hooks | useLocalStorage reuses state and persistence logic for name and theme |

## Run
Serve the repository with `python -m http.server 8000` and open http://localhost:8000. Internet access is required for pinned React 18.3.1 ES modules from esm.sh. No build step or database is needed.

## Publish
Settings > Pages > Deploy from a branch > main > / (root) > Save.
Expected URL: https://kaakshayalakshmi.github.io/advanced-react-hooks-playground/

## Manual checks
1. Search for Mouse: total ₹450. Change the unrelated counter; the filtered result remains cached under normal rendering.
2. In useCallback mode, click Parent update repeatedly; the child's function reference count stays unchanged. Switch to ordinary function mode and repeat; the count increases.
3. Add two notebooks and one mouse: total ₹610, quantity 3. Remove one notebook: ₹530. Reset: ₹0.
4. Enter a name, switch theme, reload: both preferences persist if browser storage is available. Clear preferences resets them.
5. Check mobile, tablet and desktop layouts.

## Notes
useMemo and useCallback are performance optimizations, not semantic guarantees. useCallback caches a function reference rather than preventing JavaScript from evaluating a function expression. The reducer is pure and does not mutate previous state. Custom hooks share logic, not state between independent calls. Browser storage is local to the device and origin.

## Files
- index.html: entry point
- style.css: responsive layout and themes
- app.js: React components and custom hook
- .nojekyll: static hosting
