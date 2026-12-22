# The How and Why of Writing Functions

A collection of notes, code examples, and walkthroughs exploring the mechanics and design rationale behind functions—covering parameters, return values, scope, edge cases, reusability, and how to break complex logic into clear building blocks.

---

## Why Write Functions?

* **Reusability (DRY):** Write logic once and call it wherever you need it instead of copy-pasting code.
* **Readability:** Well-named functions turn complex steps into self-documenting building blocks.
* **Maintainability:** Fix a bug or update behavior in one place rather than hunting through your entire codebase.
* **Testability:** Isolated functions with clear inputs and outputs are much easier to test and debug.

---

## What's Inside

* **Core Mechanics:** Defining and calling functions, parameters vs. arguments, and return values.
* **Scope & State:** Local vs. global variables, pure functions, and avoiding unintended side effects.
* **Clean Design:** Naming conventions, single-responsibility principle, and keeping functions small.
* **Edge Cases:** Handling invalid inputs, defaults, and early returns gracefully.

---

## Quick Example

```python
# Before: Repeated, inline logic
price_1 = 100
total_1 = price_1 + (price_1 * 0.18)

price_2 = 250
total_2 = price_2 + (price_2 * 0.18)

# After: Encapsulated in a reusable function
def calculate_total(price: float, tax_rate: float = 0.18) -> float:
    """Return the total price including tax."""
    if price < 0:
        raise ValueError("Price cannot be negative.")
    return price + (price * tax_rate)

total_1 = calculate_total(100)
total_2 = calculate_total(250)
