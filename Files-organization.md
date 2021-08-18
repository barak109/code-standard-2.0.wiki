 
# 1. Filename
- File name with .tsx needs to be `PascalCase`. E.g. `Accordion.tsx`, `MyControl.tsx`,
- File name with .ts needs to be `camelCase`. E.g.  `utils.ts`, `map.ts` etc.
- Folder name needs to be `camelCase`. E.g.  `welcomeCenter`, `utils` etc.

> Reason: Conventional across many JS teams.

<br />

# 2. Use folders
* **Component file into components folder**

* **logic file into utils folder**

 <br />
  Ex: 

        -card
             - components
                  -cardHeader
                          - CardHeader.tsx
                  -cardContent
                          - cardContent.tsx           |  
             -  utils
                  - cardLogic.ts
           |
             - Card.tsx

<br />

# 3. Feature folder

We support feature folders to organize new features in our project.

<br />

feature folder must be used per feature : 

<br />

     - privileged by bit philosophy 

<br />

     - must include its own navigation

<br />

     - prefer to include its own state management

<br />

A new feature folder should be created under src/features/myFeatureFolder, and it should contain all stuff that the feature needs including assets (only specifics assets that there is no chance could be reused in other places into the application.)

<br />

![alt text](https://user-images.githubusercontent.com/50053032/126937444-9c381a12-c3a9-4e54-b90e-58c1952a5faa.png
)

<br />

***All the generic files will be outside the featureFolder**

***All the files that we only use in the feature will be in the featureFolder**

***Assets files will be inside the root assets folder**

**Generics components (carousel, buttons...) must be located under src/components/common/**

# 4. Component logic

<br />

Component logic will be in other file and not in the component file, for example:

<br />

The logic for WelcomeCenter.tsx will be in WelcomeCenterLogic.ts and not inside Welcome center component

<br />

**Bad**  🔴

<br />

WelcomeCenter.tsx

<br />

```js

const WelcomeCenter = () => 
{

const getPartOfTheDay = () =>
{
.... return "morning"
}

return <Text>{getPartOfTheDay()}<Text>

}

```

<br />

**Good**  ✅

<br />

WelcomeCenter.tsx

<br />

```js
import { getPartOfTheDay } from './utils/WelcomeCenterLogic';

const WelcomeCenter = () => 
{

return <Text>{getPartOfTheDay()}<Text>

}

```

<br />

WelcomeCenterLogic.tsx

<br />

```js

export const getPartOfTheDay = () =>
{
.... return "morning"
}

```

<br />

### **Note! - If this logic function is a generic function and can be used in other places, please move it to the root utils folder.**

<br />

# 5. Interfaces

* Types folder - If you have a component of 'Card' and you use inside it only one interface(Props interface) put the interface inside Card.tsx file.
If you have more than one(interface or enum), create a types folder and add it there.

* Generic type - an interface that has been used in multiple places will be added inside @models.
