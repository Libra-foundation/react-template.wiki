<div align="center">
    <h1>
       About ESLint 
    </h1>
</div>

## What's ESLint?

ESLint is an analyzing tool that checks if your code respects a list of rules that you defined. It's really useful because this compels developers to code with one style and set of rules you defined. This aims to avoid bad practices and makes reviews easier and quicker, as well as increase the odds of the PR being accepted.

While ESLint is a powerful tool, it is quite painstaking and time-consuming to configure it correctly while needing a fair amount of developer background to choose the relevant rules to enable. Nonetheless, it's paradoxical because this tool helps you the most when you are a beginner at JavaScript and TypeScript by adding an extra layer of rigor.

That's why in this template, we configure it for you 😄. We have used our experiences in web development to add good practice rules. So, if you search a template with rules suitable for both, beginners and experienced developer with a lot of documentation. This template is for you 😉.

## ESLint scope

ESLint was configured to be applied to all `*.tsx` and `*.ts` files. That's indeed, all React, Jest and Typescript files that will be impacted by the rules. This template is only for Typescript, JavaScript files will be ignored.


## ESLint installed plugins

There are only three installed plugins in our ESLint configuration :
- [`typescript-eslint`](https://typescript-eslint.io/): This plugin extends ESLint to `*.ts` and `*.tsx` files.
- [`eslint-plugin-jest`](https://www.npmjs.com/package/eslint-plugin-jest): Plugin to implement more flexible rules on `*.test.*` files (Jest framework file extension). If some rules seem too strict to be applied on `*.test.*` file, open an [issue](https://github.com/Correlatio-company/react-template/issues) and explain why you think it could be better to soften this rule (please write good reasons with justifying documents).
- [`eslint-plugin-react`](https://www.npmjs.com/package/eslint-plugin-react): Useful plugin with preconfigured react rules. We use the recommended default configuration for this plugin.
- [`eslint-plugin-eslint-comments`](https://mysticatea.github.io/eslint-plugin-eslint-comments/): Include an extra rule to force developer to comment an ESLint override directives.

If you know some useful plugin to add in this template, open a new discussion in Ideas 😉.

This table list all rejected demands :

|Rule|Discussion or issue link|
|-|-|
|Empty for the moment 👀|Empty for the moment 👀|

## About ESLint rules

This documentation hold a non-exhaustive list of all rules enabled in this template. If we forgot something in the documentation, do not hesitate to [contact us](contact-libra@e-constellatio.fr) or open an [issue](https://github.com/Correlatio-company/react-template/issues). If you want an exhaustive list, you can refer to the `.eslintrc.json` file, which contains all rules and plugins installed.

❗ Disclaimer ❗ Rules given by the `eslint-plugin-react` plugin will not be explained in this wiki. To know more about these rules, please refer to [official documentation](https://www.npmjs.com/package/eslint-plugin-react) of the plugin.

### Naming convention

Leading and trailing underscore are always forbidden.

- Class methods, object literals properties, object literal methods and type methods : Must be in camel case.
```Typescript
class Employee {

    getSalary() : number {
        return 10000;
    }

}
```
- Parameters, variables, class properties, type properties, parameter properties and accessors : Must be in snake case.
```Typescript
class Employee {

    getSalary(years_in_enterprise: number) : number {
        return years_in_enterprise * 10000;
    }

}
```
- Boolean variables, class properties, object literal properties, type properties and parameter properties : Must be in snake case prefixed by “is_”.
```Typescript
class Employee {

    getSalary(years_in_enterprise: number) : number {
        let is_an_old_person = true;
        if(is_an_old_person){
            return years_in_enterprise * 10000 * 10;
        }
        else{
            return years_in_enterprise * 10000 / 2;
        }

    }

}
```
- Boolean `const` variables, class properties, object literal properties, type properties, parameter properties and accessors : Must be in upper case prefixed by “IS_”.
```Typescript
class Employee {

    getSalary(years_in_enterprise: number) : number {
        const IS_AN_OLD_PERSON = true;
        if(IS_AN_OLD_PERSON){
            return years_in_enterprise * 10000 * 10;
        }
        else{
            return years_in_enterprise * 10000 / 2;
        }

    }

}
```
- Enum members : Must be in upper case.
```Typescript
enum PersonCharacteristics{
  SEX;
  SIZE;
}
```
- Functions, classes, interfaces, type aliases, enums and type parameters : Must be in pascal case.
```Typescript
function WorkProperly(){
    return false
}
```

### Relevant rules

ESLint's directives must be comment. This rule was included by [`eslint-plugin-eslint-comments`](https://mysticatea.github.io/eslint-plugin-eslint-comments/) plugin. A short example of how to comment an ESLint directive :

```Typescript
/* eslint-disable @typescript-eslint/naming-convention -- I'm a comment */
```