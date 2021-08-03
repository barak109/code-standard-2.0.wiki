## First sight:
* New file according to [convention](https://github.com/barak109/code-standart-2.0/wiki/Files-organization), PascalCase.tsx for components [+ new folder in camelCase] camelCase.ts for others service.
* Component file in component [folder](https://github.com/barak109/code-standart-2.0/wiki/Files-organization#2-use-folders), service file, in services/utils folders….
Test files in __tests__ folder
* Mock files with extension *.mock.ts or *.mock.json ONLY and located in __tests__ folder
 
 
## Second sight:
* Colors name should be [color](https://github.com/barak109/code-standart-2.0/wiki/Specific-To-MyAtt-Client#1-colors) descriptive and not goal descriptive, BLACK_BUTTON_BORDER_FOR_INSURANCE_WITH_USER_WITHOUT_MONEY…..but prefer LIGHT_BLACK…..
* No direct access to [store.getState()](https://daveceddia.com/access-redux-store-outside-react/) by default, use useSelector – allowed only when there is no other choice.
* Do not add [interfaces](https://github.com/barak109/code-standart-2.0/wiki/Files-organization#5-interfaces) in existing components files or services, add interfaces into dedicated files into features folder or in @models if it is a general type used by many features
* Do not allow console.log or console.error, use the new logger [myAttLogger]
* Make sure there is no “any” in the code, only real type. If any is really necessary prefer Record<string, any>
* No [letter variable](https://softwareengineering.stackexchange.com/questions/285288/is-the-use-of-one-letter-variables-encouraged) e.g. for(let i=0; i<10…..), in general use self explained variable names
* [Return value](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/explicit-function-return-type.md) type at the end of each function
* Each new reducer must be written with redux toolkit only
* If the PR contains some common/components modification, make sure they do not tie the component to a specific feature (adding specific analytics into a general component for example)
* No more hard coded cato or labels fallback, each fallback must be taken from i18n
* Core business logic in BE
* Accessibility should be part of the PR
 
## UT:  
* New test with testing library only, even if the existing file contains enzyme tests, invest time to do the new tests with testing library  - modifying existing enzyme test is allowed but not adding new ones.
* Use Comment [// Arrange // Act // Assert](https://medium.com/@pjbgf/title-testing-code-ocd-and-the-aaa-pattern-df453975ab80) in each test.
* Use [“it”](https://jestjs.io/docs/api#testname-fn-timeout) rather than “test” and check that the test title is in comprehensible English – self descriptive – correct sentence start with  it(“Should……”, ()=> ……
 