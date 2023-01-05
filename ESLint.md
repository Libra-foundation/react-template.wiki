<div align="center">
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/eslint/eslint-original.svg" alt="ESLint logo" height="150px"/>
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

- Destructured variables and parameters : Haven't any convention
```Typescript
// No pizza for them
```
- Readonly class properties, types properties, parameter properties, variables, object literal properties, accessors and enum members : Must be in `UPPER_CASE`
```Typescript
// Class property
class Pizza{
    readonly TOMATO: string;
}
```
```Typescript
// Type property
type PizzaDough{
    readonly FLOUR: number;
}
```
```Typescript
// Parameter property
function CookingPizza(readonly DEGREES: number, readonly TIME: number){
    return void
}
```
```Typescript
// Variable
const FORK : string = '';
```
```Typescript
// Object literal property
interface Knife{
    readonly LENGTH : number; 
}
```
```Typescript
// Accessor
get CLIENTCOMMAND(){
}
```
```Typescript
// Enum members
enum ingredients{
    TOMATO = 10
}
```
- Readonly boolean class properties, types properties, parameters properties, object literal properties, accessors and variables: Must be in `UPPER_CASE` and prefixed by an `IS_`
```Typescript
// Class property
class Pizza{
    readonly IS_TOMATO: boolean;
}
```
```Typescript
// Type property
type PizzaDough{
    readonly IS_FLOUR: boolean;
}
```
```Typescript
// Parameter property
function CookingPizza(readonly IS_LONG : boolean){
    return void
}
```
```Typescript
// Object literal property
interface Knife{
    readonly IS_SHARP : boolean; 
}
```
```Typescript
// Variable
const IS_FORK : boolean = true;
```
- Class methods, object literal methods, type methods, class properties, type properties, parameter properties, object literal properties and accessors : Must be in `camelCase`
```Typescript
// Class method
class PizzaChief{
    function makePizza(){
    }
}
```
```Typescript
// Object literal method
client: {
    eatingALot : eating(),
}
```
```Typescript
// Type method
type PizzaDough{
    mixWaterAndFlour : mix(),
}
```
```Typescript
// Class property
class Pizza{
    pizzaDough: string;
}
```
```Typescript
// Type method
type PizzaDough{
    cheeseSlice: string,
}
```
```Typescript
// Parameter property
function CookingPizza(returnPizza: number){
    return void
}
```
```Typescript
// Object literal property
interface Knife{
    lengthOfBlade : number; 
}
```
```Typescript
// Accessor
get clientOpinion{
}
```
- Boolean class methods, object literal methods, type methods, class properties, type properties, parameter properties, object literal properties and accessors : Must be in `camelCase` and prefixed by an `is`
```Typescript
// Class method
class Pizza{
    
}
```
- Parameters and variables : Must be in `snake_case`
- Boolean parameters and variables : Must be in `snake_case` and prefixed by an `is_`
- Functions, classes, interfaces, type aliases, enums, type parameters and variables which contain functions : Must be in `PascalCase`

### Relevant rules

ESLint's directives must be comment. This rule was included by [`eslint-plugin-eslint-comments`](https://mysticatea.github.io/eslint-plugin-eslint-comments/) plugin. A short example of how to comment an ESLint directive :

```Typescript
/* eslint-disable @typescript-eslint/naming-convention -- I'm a comment */
```