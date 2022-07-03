# Coding Standards

Coding standards help keep code bases looking and feeling similar across all repositories. It is important that when someone looks at one section of code, they feel like it was written using the same standards as another portion of the code base.

In both of the main repositories, we use ESLint and Prettier to maintain most of our coding standards, but this document will serve as an outline to walk any new developer through both the items that are covered by our linters and those that are not.

## Common standards

These are the standards that everything in TypeScript, JavaScript, React, and Nest.js have in common

### Single Quotes

Prefer single quotation marks over double quotation marks. This is the most common preference of JavaScript/TypeScript developers.

<details>
<summary>Usage</summary>
<br />

❌ Incorrect usage:

`const str = "hello world!"`

`const heSaid = "He said 'hi!'"`

✔️ Correct usage:

`const str = 'hello world!'`

`const heSaid = 'He said "hi!"'`

```const backTicks = `He said ${str}` ```

</details>

### Trailing Comma

Arrays/lists/object properties split over separate lines will have a comma on every line (including the last line). This allows any later edits done to arrays, lists, and object properties to be done without looking for a missing comma.

<details>
<summary>Usage</summary>
<br />

❌ Incorrect Usage:

```javascript
const func = (
  param1,
  param2
) {...}
```

```javascript
const arr = [
  item1,
  item2
];
```

```javascript
const obj = {
  prop1,
  prop2
};
```

✔️ Correct Usage:

```javascript
const func = (
  param1,
  param2,
) {...}
```

```javascript
const arr = [
  item1,
  item2,
];
```

```javascript
const obj = {
  prop1,
  prop2,
};
```

</details>

### Semi

Always prefer using semi colons wherever possible. Removing colons can sometimes have unintended and extremely difficult to debug errors/issues.

<details>
<summary>Usage</summary>
<br />

❌ Incorrect Usage:

`const obj = { name: 'Name' }`
`const func = () => { console.log('hi!') }`

✔️ Correct Usage:

`const obj = { name: 'Name' };`
`const func = () => { console.log('hi!'); };`

</details>

### Arrow Parentheses

<details>
<summary>Usage</summary>
<br />

Prefer using arrow parentheses, even when unnecessary. This keeps all arrow parentheses looking the same across the board.

❌ Incorrect Usage:

`const func = (res => { console.log(res) }; );`

✔️ Correct Usage:

`const func = ((res) => { console.log(res) }; );`

</details>

### Tab Width

Tab width in all projects is 2 spaces. This keeps nested code blocks closer to the left, which makes code easier to read on smaller screens.

<details>
<summary>Usage</summary>
<br />

❌ Incorrect Usage:

```javascript
const func = () => {
    console.log('hi!');
};
```

✔️ Correct Usage:

```javascript
const func = () => {
  console.log('hi!');
};
```

</details>