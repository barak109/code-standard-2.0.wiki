# 1. Colors

### A. Names:
 
  * You need to use colors inline if you want to get DarkMode/LightMode changes

  * Colors name should be the color variety and not the use of the color - 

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

### B. Don't call Colors every time
 
 Ex:
 <br />

**Bad**  🔴

```
export default (): ReactElement => {

  return (
    <View style={{ backgroundColor: Colors().WHITE }}>
       <View style={ { backgroundColor: Colors().DARK_GREY }}/>
      </View>
});

```

 <br />

**Good**  ✅

```

export default (): ReactElement => {
  const { WHITE, DARK_GREY } = Colors();

  return (
    <View style={{ backgroundColor: WHITE }}>
       <View style={ { backgroundColor: DARK_GREY }}/>
      </View>
});

```

 <br />

### C. Colors should be inline to keep track if we are in light/dark mode.
 
 Ex:
 <br />

**Bad**  🔴

```
export default (): ReactElement => {
  return (
    <View style={styles.container}>
       <View style={termsAndConditionsContainer}/>
      </View>
});

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor:Colors().WHITE
  },
  termsAndConditionsContainer: {
    marginBottom: 48,
    backgroundColor:Colors().DARK_GREY
  },
});

```

 <br />

**Good**  ✅

```

export default (): ReactElement => {
  const { WHITE, DARK_GREY } = Colors();

  return (
    <View style={[styles.container,{ backgroundColor: WHITE }]}>
       <View style={[styles.termsAndConditionsContainer, { backgroundColor: DARK_GREY }]}/>
      </View>
});

const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
  termsAndConditionsContainer: {
    marginBottom: 48,
  },

```

 <br />

# 2. i18n - fallback labels

* For fallback labels use our i18n mechanism and there you need to include support with EN and ES.

 <br />

Ex:

 <br />

```js
import { translate } from '@common/utils/i18n';

const { goodMorning, goodAfternoon, goodEvening, goodNight } = translate('welcomeCenter');
```

* If it 'nonDifferingColors' we can use it in the StyleSheet.

 <br />

# 3. myAttLogger

* Don't use 'console.log' or 'console.error' to catch errors, use the new logger myAttLogger located in 'myAttLogger.ts'






