**Wiki Definition:** In information technology and computer science, a program is described as stateful if it is designed to remember preceding events or user interactions; the remembered information is called the state of the system.

**setState:**
* setState() is the only legitimate way to update state after the initial state setup.
* whenever you want to update the state you pass an object to setState()

For instance to update a value it looks like this
```
setState({ searchTerm: event.target.value })
```
* The object contains the part of the state we want to update which, in this case, is the value of searchTerm. 
* React takes this value and merges it into the object that needs it.

**Accessing the previous state:**
When building React applications, there are times when you'll want to calculate state based the component’s previous state. You cannot always trust this.state to hold the correct state immediately after calling setState(), as it is always equal to the state rendered on the screen.

* state can be asynchronus which you must be aware of so you will need to use an updater when performing operations

previously the function would look like this
```
changeCount = () => {
  this.setState({ count: this.state.count - 1})
}
```
but to take into account the asynchronus nature you would need to design it more like this
```
changeCount = () => {
  this.setState((prevState) => {
    return { count: prevState.count - 1}
  })
}
```
* Now we are not depending on the result of this.state. The states of count are built on each other so we are able to access the correct state which changes with each call to changeCount().

* setState() should be treated asynchronously — in other words, do not always expect that the state has changed after calling setState().