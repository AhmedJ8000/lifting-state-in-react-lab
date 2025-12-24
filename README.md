# Latabat React Lab: Lifting State

## Introduction
This lab demonstrates **lifting state** in React. The app has two exercises:
1. **Exercise 1**: Lifted Counter State  
2. **BONUS Exercise 2**: Shopping Cart Count  

The goal was to make sure that components which need the same state **share it via props** instead of maintaining separate local state.

---
## Exercise 1: Lifted Counter State

### Problem

Originally, the `counter` state was inside a single component. The `counter` was split into two components:

- `CounterDisplay.jsx` – Displays the current count  
- `CounterControls.jsx` – Contains + and − buttons to update the count  

Without shared state, clicking the buttons **did not update** the display.

---

### Solution / Changes

1. Lifted `count` state to `App.jsx`:

```jsx
const [count, setCount] = useState(0);
```

2. Passed `count` and `setCount` as `props` to child components

```jsx
<CounterDisplay count={count} />
<CounterControls count={count} setCount={setCount} />
```

3. Updated `CounterControls` to use `props` for updating the state:
```jsx
<button onClick={() => setCount(count + 1)}>+</button>
<button onClick={() => { if (count > 0) setCount(count - 1) }}>−</button>
```

4. `CounterDisplay` now reads the count from `props`:
```jsx
<h2 className="counter-value">{count}</h2>
```

## BONUS Exercise 2: Shopping Cart

### Problem
Initially, `ProductList` and `CartSummary` each had separate local state for `cartCount`.

Clicking `Add to Cart` in `ProductList` did not update `CartSummary`.

### Solution / Changes
1. Lifted `cartCount` state to App.jsx:
```jsx
const [cartCount, setCartCount] = useState(0);
```
2. Passed `cartCount` and `setCartCount` as `props` to child components:
```jsx
<CartSummary cartCount={cartCount} />
<ProductList cartCount={cartCount} setCartCount={setCartCount} />
```
3. Updated `ProductList` to increment the shared state:
```jsx
<button onClick={() => setCartCount(cartCount + 1)}>
  Add to Cart
</button>
```
4. `CartSummary` displays the shared state:
```jsx
<p className="cart-count">{cartCount} items</p>
```
**Result**: Clicking "Add to Cart" now updates the cart count in CartSummary in real time.

| Component         | Change Description                                                              |
| ----------------- | ------------------------------------------------------------------------------- |
| `App.jsx`         | Lifted `count` and `cartCount` state; passed them as `props` to child components. |
| `CounterDisplay`  | Reads `count` from `props`; no local state needed.                                |
| `CounterControls` | Uses `count` and `setCount` from `props` to update `counter`.                       |
| `ProductList`     | Uses `cartCount` and `setCartCount` from `props`; no local state.                 |
| `CartSummary`     | Reads `cartCount` from `props`; no local state.                                   |