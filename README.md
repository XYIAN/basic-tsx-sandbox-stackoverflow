# basic-tsx-sandbox-stackoverflow

A scratch React + TypeScript project where I wrote small, self-contained examples to answer questions on Stack Overflow.

**Status: frozen, not maintained.** This is a time capsule from late December 2023 to January 2024 (first commit 2023-12-27, last commit 2024-01-20). It was bootstrapped with Create React App, which has since been deprecated, and its dependencies are intentionally left as they were. The source code is untouched.

## Stack (as it was)

- Create React App (`react-scripts` 5.0.1)
- React 18.2 and TypeScript 4.9
- `react-hook-form` 7.49

## Examples (under `src/components`)

| Folder | What it is |
| --- | --- |
| `arrayQuestions/` | `moveLastItem`: pops the last item from one array and pushes it onto another. |
| `dashboardExample/` | A small dashboard of clickable month cards that open a detail view. Its source comment links the Stack Overflow question it was written for: [How to open a new component in React using Material UI](https://stackoverflow.com/questions/77724502/how-to-open-a-new-component-in-react-using-material-ui/77725166#77725166). |
| `drinkMixer/` | `CreateCocktail`: a `react-hook-form` form with a dynamic list of ingredient rows. |
| `hookForm/` | `CarList`: a `react-hook-form` form where choosing the "Other" option (id 5) reveals a free-text brand input. This is the example mounted by `src/App.tsx`. |
| `objectSortExample/` | Sorts a list of cities by name and groups them by first letter. |
| `other/` | `MapExample`: renders a list from an array with `.map()` and keys. |

Only the dashboard example has a Stack Overflow link recorded in this repo; the questions for the others are not noted, so no links are given.

## Running it (may no longer work)

```sh
npm install
npm start
```

Only `CarList` is mounted in `src/App.tsx`; import the other components there to try them. I have not tried to make these old dependencies install on a current Node version.
