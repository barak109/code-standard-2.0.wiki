
### 1. Keep components small and function-specific 🤏

As we all know, with React, it’s possible to have huge components that execute a number of tasks. But a better way to design components is to keep them small. Ideally, a single component should render a specific bit of your page or modify a particular behavior. There are many advantages to this:

* Function-specific components can be standalone, which makes testing and maintenance easier.
* Each small component can be reused across multiple projects.
* With smaller components, it’s easier to implement performance optimizations.
* It’s easier to update smaller components.
* Bigger components have to perform harder and may be difficult to maintain.

**Note:**
**A rule of thumb, don't move to another file any small component,**
**only when you have a lot of components or a big component with a lot of content.**

**e.g 'renderHoursText' as in the example**
 


**Bad**  🔴
```js
const Card = ({}: ): React.ReactElement => {
   
    const renderCircle = () => {
        return (
           <View><View/>
        );
        };
  
// example for long jsx that we should move it to another file
      const renderOpeningHours = () => {
        return (
          <Text maxFontSizeMultiplier={blabla} style={blabla}>
            <Text style={[styles.hoursLabelTextStyle, { color: Colors().SPECIAL_DARK_GREY }]}>
              {hoursLabel}
            </Text>
              <Text style={[styles.hoursLabelTextStyle, { color: Colors().SPECIAL_DARK_GREY }]}>
              {hoursLabel}
              </Text>
            <Text style={[styles.hoursLabelTextStyle, { color: Colors().SPECIAL_DARK_GREY }]}>
              {hoursLabel}
              </Text>
            <Text style={[
              styles.hoursTextStyle,
              {
                color: isOpen
                  ? Colors((isDarkMode && isSelected) ? 'dark' : 'light').DARK_GREEN
                  : Colors((isDarkMode && isSelected) ? 'dark' : 'light').DARK_RED
              }
            ]}>{isOpen ? openLabel : closedLabel}</Text>
            {blabla}
          </Text>
        );
      };
  
// example for long jsx that we should move it to another file
      const renderAccountInfo = () => {
        return (
          <Text maxFontSizeMultiplier={blabla} style={blabla}>
            <Text style={[styles.hoursLabelTextStyle, { color: Colors().SPECIAL_DARK_GREY }]}>
              {hoursLabel}
            </Text>
            <Text style={[styles.hoursLabelTextStyle, { color: Colors().SPECIAL_DARK_GREY }]}>
              {hoursLabel}
            </Text>
            <Text style={[styles.hoursLabelTextStyle, { color: Colors().SPECIAL_DARK_GREY }]}>
              {hoursLabel}
            </Text>
            <Text style={[styles.hoursLabelTextStyle, { color: Colors().SPECIAL_DARK_GREY }]}>
              {hoursLabel}
            </Text>
            <Text style={[styles.hoursLabelTextStyle, { color: Colors().SPECIAL_DARK_GREY }]}>
              {hoursLabel}
            </Text>
            <Text style={[
            ]}>{isOpen ? openLabel : closedLabel}</Text>
            {blabla}
          </Text>
        );
      };

    return (
    <View style ={styles.cardStyle}>
    {renderCircle()}
    {renderOpeningHours()}
    {renderInfoText()}
    </View>
  };
```


**Good**  ✅
```js
import OpeningHours from './components/OpeningHours'
import AccountDetails from './components/AccountDetails'


const Card = ({}: ): React.ReactElement => {
   
    return (
    <View style ={styles.cardStyle}>
    <OpeningHours>
    <AccountDetails>
    </View>
  };
```

<br/>

### 2. Put style in 'StyleSheet.create'


**Bad**  🔴

```js
const Example = ({}): React.ReactElement => {
   
    return (
    <View style ={{alignItems: 'center', justifyContent: 'space-between', width: 50, height: 200}}>
    </View>
  );
}
```

**Good**   ✅

```js
const Example = ({}): React.ReactElement => {
  return <View style={styles.root}></View>;
};

const styles = StyleSheet.create({
  root: {
    alignItems: 'center',
    justifyContent: 'space-between',
    width: 50,
    height: 200
  },
});

```

<br/>

### 3. Don't destructure big props and don't use big interfaces for props use

* If you have many props to a single component, don't destructure it
* Don't pass too many properties to a component.

**Bad**  🔴

```js
const Card = ({
  width,
  height,
  isLast,
  paddingHorizontal,
  availability,
  distanceLabel,
  hoursLabel,
  storeName,
  isSelected,
  pinLetter,
  futureLabel,
  isOpen,
  themeMode,
  callButton,
  mapButton,
  storeDetailButton,
  accessibilityLabelForIndex,
  label,
  futureStoreStatus,
  openLabel,
  closedLabel
}: CardProps): React.ReactElement => {
  
  return (
    <Text style ={styles.storeName}>
    {storeName}
    </Text>
 // and etc...
  );
};
```

**Good**   ✅

```js
const Card = (props: CardProps): React.ReactElement => {
  
  return (
    <Text style={[{ paddingHorizontal, height }, isLast ? { width: SCREEN_WIDTH } : { width }]}>
     {props.storeName}
    </Text>
 // and etc...
  );
};

```

<br/>

### 4. testID prop


testID prop should be camelCase. E.g. 'backButtonText', 'titleText' 

<br/>

## Hooks


### 5. Functional Components over Class Components

React introduced the concept of [Hooks](https://reactjs.org/docs/hooks-intro.html) with version 16.8. React Hooks enable us to use state, lifecycle methods and other React features within a functional component. Previously, these were available only within class components.

For benfits read [here](https://reactjs.org/docs/hooks-intro.html#motivation)

<br/>

### 6. Don't use multiple useState consts

It makes the code longer and you need to do multiple set_nameOfTheState whenever you need a change. 

**A better solution is to split the state into multiple state variables based on which values tend to change together.**

**Bad**  🔴

```js

export const Card = (props) => {
    const [city, setCity] = useState<string>('');
    const [zipCode, setZipCode] = useState<string>('');
    const [address, setAddress] = useState<string>('');
    const [location, setLocation] = useState<string>('');
    const [house, setHouse] = useState<string>('');
    const [firstName, setFirstName] = useState<string>('');
    const [lastName, setLastName] = useState<string>('');
    const [age, setAge] = useState<string>('');
    const [birth, setBirth] = useState<string>('');
    const [gender, setGender] = useState<string>('');
    const [country, setCountry] = useState<string>('');
    const [state, setState] = useState<string>('');
    const [phone, setPhone] = useState<string>('');
    const [email, setEmail] = useState<string>('');
    const [motherName, setMotherName] = useState<string>('');
    const [fatherName, setFatherName] = useState<string>('');
    const [grandpaName, setGrandpaName] = useState<string>('');
    const [sisterName, setSisterName] = useState<string>('');

    return (
        <View/>
    );
};

```

**Good**   ✅

```js

export const Card = (props) => {
   const [location, setLocation] = useState({ city: 0, zipCode: 0, address: 100, gps: 100,house:1 });
   const [user, setUser] = useState({ firstName: 'fd', lastName: 'ds', age: 10, birth: 
   '10.2.12',gender:1,country:'ds',state:'ds',phone:'05',email:'da' })
   const [family, setFamily] = useState({ motherName: 'ds', fatherName: 'a', grandpaName: 'a', sisterName: 'd',house:1 });

    return (
        <View/>
    );
};

```

Support [Link](https://reactjs.org/docs/hooks-faq.html#should-i-use-one-or-many-state-variables)

<br/>

### 7. Extract ternary function to const


**Bad**  🔴

```js

const CloseIcon = () => {
  return( isDarkMode() ? <Image style={iconStyle} source={whiteCloseIcon} /> : <Image style={iconStyle} source={darkCloseIcon} />;
  )
};

```
Or

```js

const CloseIcon = () => {
  return( <Image style={iconStyle} source={isDarkMode() ? whiteCloseIcon : darkCloseIcon} />;
  )
};

```

**Good**   ✅

```js

const CloseIcon = () => {

  const imageSource = isDarkMode() ? whiteCloseIcon : darkCloseIcon ;

  return( <Image style={iconStyle} source={imageSource} />;
  )
};
```


<br/>


### 8. Don't use anonymous functions inside JSX handlers

Since anonymous functions aren’t assigned an identifier (via const/let/var), they aren’t persistent whenever this functional component inevitably gets rendered again. This causes JavaScript to allocate new memory each time this component is re-rendered instead of allocating a single piece of memory only once when using “named functions”.

https://www.digitalocean.com/community/tutorials/react-keep-react-fast

**Bad**  🔴

```js

const CloseIcon = () => {
  return( <Button onPress = {()=> {someFunc(1,2)} }>;
  )
};

```

**Good**   ✅

```js

const onPressCloseIcon = () =>
{
someFunc(1,2)
}
const CloseIcon = () => {
  return( <Button onPress = { onPressCloseIcon }>;
  )
};

```

<br/>

## Redux

### 9. Redux with Hooks

React Redux now offers a set of hook APIs as an alternative to the existing connect() Higher Order Component. These APIs allow you to subscribe to the Redux store and dispatch actions, without having to wrap your components in connect().

These hooks were first added in v7.1.0.

**Use:**

**useSelector() instead mapStateToProps**

**useDispatch() instead mapdispatchtoprops**

For more information: [Redux Hooks](https://react-redux.js.org/api/hooks#usedispatch)

<br/>

### 10. Don't use direct access to store.getState() inside components, use useSelector.

- Also don't distructure a property as I mentioned in the "Bad" section
 because it will cause a new rendering for any changed parameter in "globalState".

Ex:
 <br />

**Bad**  🔴

```
 const { language } = store.getState()?.globalStateReducer?.globalState;
```

 <br />

**Good**  ✅

```
const language  = useSelector((state: RootState) => state?.globalStateReducer?.globalState.language);
```

 <br />

### 11. Redux Toolkit

   * Each new reducer must be written with [Redux Toolkit](https://redux-toolkit.js.org/)

