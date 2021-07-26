# 1. Colors

### A.
 
###  * You need to use colors inline if you want to get DarkMode/LightMode changes

###  * Colors name should be the color variety and not the use of the color - 

 Ex:
 <br />

**Bad**  🔴

```
BLACK_BUTTON_BORDER_FOR_INSURANCE
```

 <br />

**Good**  ✅

```
LIGHT_BLACK
```

 <br />

### B. To see changes

For using the Colors mechanism you need to use 'useColorScheme();' in the root of your component feature.

```js

import { useColorScheme } from 'react-native-appearance';

export default (): ReactElement => {
  useColorScheme();

  return (
  ...
  );
};

```






