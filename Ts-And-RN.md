
# 2. Redux
  
###   - Don't use direct access to store.getState() inside components, use useSelector.

Ex:
 <br />

**Bad**  🔴

```
 const { language } = store.getState()?.globalStateReducer?.globalState;
```

 <br />

**Good**  ✅

```
const { language } = useSelector((state: RootState) => state?.globalStateReducer?.globalState);
```

 <br />

###   - Each new reducer must be written with [Redux Toolkit](https://redux-toolkit.js.org/) only

 <br />

# 3. Interfaces 

 <br />

•	Do not add interfaces in existing components files or services, add interfaces into dedicated files into features folder or in @models if it is a general type used by many features

 <br />

# 4. General 


•  Use reasonable names for parameters and not const i or 'for(let i=0; i<10…..)'

 <br />

•  Return value type at the end of the function 

  <br />
  Ex: 

  <br />

const getPartOfDay = (): **string** => {... return "morning"}

 <br />



