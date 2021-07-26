 
<br />

# 1. Filename
Name files with .tsx need to be `CamelCase`. E.g. `Accordion.tsx`, `MyControl.tsx`,
Name files with .ts need to be `camelCase`. E.g.  `utils.ts`, `map.ts` etc.

> Reason: Conventional across many JS teams.

<br />

# 2. Use folders
Component file in component folder, logic file in utils folder

# 3. Feature folder

We support only one way to organize folders in the project.

<br />

feature folder must be used per feature : 

<br />

     - privileged by bit philosophy 

<br />

     - must include its own navigation

<br />

     - must include its own state management

<br />

Feature folder - The new approach for new features

<br />

A new feature folder should be created under src/features/myFeatureFolder, and it should contains all stuff that the feature needs including assets (only specifics assets that there is no chance they could be reused in other places into the application.)

<br />

![alt text](https://user-images.githubusercontent.com/50053032/126936600-da02fb73-fb43-4d58-b913-1e15869dd4bf.png
)

<br />

***All the generic files will be outside the featureFolder**

***All the files that we only use in the feature will be in the featureFolder**

**Generics components (carousel, buttons...) must be located under src/components/common/**
