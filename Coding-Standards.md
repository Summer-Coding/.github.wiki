# Coding Standards

Coding standards help keep code bases looking and feeling similar across all repositories. It is important that when someone looks at one section of code, they feel like it was written using the same standards as another portion of the code base.

In both of the main repositories, we use ESLint and Prettier to maintain most of our coding standards, but this document will serve as an outline to walk any new developer through both the items that are covered by our linters and those that are not.

## Common standards

These are the standards that everything in TypeScript, JavaScript, React, and Nest.js have in common

### Single Quotes

Prefer single quotation marks over double quotation marks. This is the most common preference of JavaScript/TypeScript developers.

Incorrect usage:

`const str = "hello world!"`

`const heSaid = "He said 'hi!'"`

Correct usage:

`const str = 'hello world!'`

`const heSaid = 'He said "hi!"'`

```const backTicks = `He said ${str}` ```