
## Predictions (Task 1)

| Line | My prediction | Actual |
|------|---------------|--------|
| C1 | 101 | |
| C2 | 102 | |
| C3 | 1 | |
| C4 | true | |
| C5 | false | |
| Order of D1 to D5 | D1, D2, D3, D5, D4 | |

## Hoisting

## Predictions (Task 1)

| Line | My prediction | Actual |
|------|---------------|--------|
| C1 | 101 | 101 |
| C2 | 102 | 102 |
| C3 | 1 | 1 |
| C4 | true | true |
| C5 | false | false |
| Order of D1 to D5 | D1, D2, D3, D5, D4 | D1, D2, D3, D5, D4 |

`other()` starts at 1 because each call to makeCounter() creates its own private count variable.

## Hoisting

Error: Uncaught ReferenceError: Cannot access 'isPass' before initialization

Explanation: Function declarations are hoisted, but a const variable containing an arrow function cannot be accessed before initialization.

## this

The arrow function does not have its own this, so this.label does not refer to the broken object. A short method should be used because its this refers to the object that calls it.

## Objects and JSON (Task 2)

1. G2 and G3 look similar. Why did only G3 change the original object?

G2 created a separate object using spread, so changing copy did not affect record. G3 assigned record to same, so both variables refer to the same object.

2. Why is F2 undefined, and how would you fix it?

F2 is undefined because arrow functions do not have their own this. I would fix it by using a normal method named read().

3. When is ?? better than ||?

The ?? operator is better when zero or false is a valid value because it only replaces null or undefined.

4. Which error name did JSON.parse produce for single-quoted text?

SyntaxError.

5. localStorage can only keep text. How do JSON.stringify and JSON.parse solve this?

JSON.stringify converts an object into text for storage. JSON.parse converts that text back into a JavaScript object.

## Sorting

Sorting should use a copy of the records array. Using [...records] prevents the original data from being rearranged when the user changes the sort order.

## Validation

The ^ and $ anchors make sure the course code matches the entire input. Without them, a valid-looking course code could appear inside an invalid longer value.
