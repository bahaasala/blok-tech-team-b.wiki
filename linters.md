# Linters & Formatters

## What is a Linter?

A linter is a tool to help you improve your code. But in what ways does it do that? The answer is: by analyzing your source code looking for problems.

![image](https://github.com/bahaasala/blok-tech-team-b/assets/118165939/a14f7543-69a4-496c-b1c3-8e3dcfc9d17b)

## Chosen Linter, rules and customization

!!NOG GEEN KEUZE

As a team we chose ESLint because of it's ease of use. It helps easily identify and quickly find issues in the code.
It automatically fixes many problems with its syntax-aware features. You can customize ESLint by writing your own rules, making it work exactly as needed for your project. While the developer is coding, the linter makes sure the code doesn't have any problems according to the linter before pushing to their branch.

To make sure all developers all developers are using the same linting rules. We have a settings.json file in our repository for all developers to use. Simply by copying and pasting the rules into the developers settings.json. We have rules such as: formatting on paste, type and save.

Here's the settings used:

```
{
  "eslint.format.enable": true,
  "editor.defaultFormatter": "rvest.vs-code-prettier-eslint",
  "editor.formatOnPaste": false, // required
  "editor.formatOnType": false, // required
  "editor.formatOnSave": true, // optional
  "editor.formatOnSaveMode": "file", // required to format on save
  "files.autoSave": "onFocusChange", // optional but recommended
  "vs-code-prettier-eslint.prettierLast": false // set as "true" to run 'prettier' last not first
}
```

## Chosen Formatter, rules and customization

![](https://raw.githubusercontent.com/wiki/bahaasala/blok-tech/img/prettier.jpg)

As a team, we chose to use Prettier because of its extensive features and compatibility with various programming languages such as JavaScript, HTML, CSS, SCSS, and markdown files. We installed this as an extension in our Visual Studio Code. Every time the developers are done with their code the format the file with prettier. This makes all code styled in the same consistent way, this improves readability for all developers working on the project.

The benefits of using prettier:
* Automated formatting saves time.
* Reduces style discussions in code reviews.
* Saves energy and effort.

> References:
>
> - Testim. (2021, 23 augustus). What Is a Linter? Here’s a Definition and Quick-Start Guide. AI-driven E2E automation with code-like flexibility for your most resilient tests. https://www.testim.io/blog/what-is-a-linter-heres-a-definition-and-quick-start-guide/
> - GitHub: Let’s build from here. (z.d.). GitHub. https://raw.githubusercontent.com/
> - hAarthi. (2023). How to Start Linting your JavaScript Code? Atatus Blog - For DevOps Engineers, Web App  Developers and Server Admins. https://www.atatus.com/blog/how-to-start-linting-your-javascript-code/#jshint
> - Prettier · Opinionated Code Formatter. (z.d.). https://prettier.io/
