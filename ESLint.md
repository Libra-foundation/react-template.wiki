<div align="center">
    <h1>
       About ESLint 
    </h1>
</div>

## What's ESLint?

ESLint is an analyzing tool that checks if your code respects a list of rules that you defined. It's really useful because this compels developers to code as one mind that you define. It's to avoid bad practices and keep time because your pull request will not disapprove too many times.

Furthermore, it's a powerful tool but really difficult to configure, you need a great developer background to configure it properly. Nonetheless, it's paradoxical because it's when you start to code that is more useful.

Don't worry ! In E-constellatio react template, we configure it for you 😄. We have used our strong experiences in web development to add good practice rule. So, if you search a template with restrictive rules and a lot of documentation. This template is for you 😉.

## ESLint scope

ESLint was configured to be applied in all `*.tsx`, `*.ts` and `*.test.*` files. That's indeed, all React, Jest and Typescript scripts will be impacted by rules. This template is only for Typescript, JavaScript files will ignore.


## ESLint installed plugins

There are only three installed plugins in ESLint configuration :
- [`typescript-eslint`](https://typescript-eslint.io/): This plugin extends ESLint to `*.ts` and `*.tsx` files.
- [`eslint-plugin-jest`](https://www.npmjs.com/package/eslint-plugin-jest): Plugin to implement more flexible rules on `*.test.*` files (Jest framework file extension). If some rules seem too strict to be applied on `*.test.*` file, open an issue and explain why you think it could be great to implement (please write good reasons with justifying documents).
- [`eslint-plugin-react`](https://www.npmjs.com/package/eslint-plugin-react): Useful plugin with preconfigured react rules. Our configuration is based on them with stronger rules.

If you know some useful plugin to implement in this template, open a new discussion in Ideas 😉.

This table list all rejected demands :

|Rule|Discussion or issue link|
|-|-|
|Empty for the moment 👀|Empty for the moment 👀|

## About ESLint rules

This documentation hold a non-exhaustive list of all rules implements in this template. If we forgot something in documentation, do not hesitate to [contact us](contact-libra@e-constellatio.fr) or open an issue.

❗ Disclaimer ❗ Implemented rules given by `eslint-plugin-react` will not explicate in this wiki. To know more about these rules, please refer to [official documentation](https://www.npmjs.com/package/eslint-plugin-react) of this plugin.

