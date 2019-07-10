**Asynchronous**
* adjective
* not occurring at the same time.
* (of a computer or other electrical machine) having each operation started only after the preceding operation is completed.
Computers, Telecommunications. of or relating to operation without the use of fixed time intervals (opposed to synchronous).

**When you call an asynchronous API, there are two crucial moments in time:**

* the moment you start the call
* the moment when you receive an answer (or a timeout)

**For any API request you'll want to dispatch at least three different kinds of actions:**

* An action informing the reducers that the request began.
* An action informing the reducers that the request finished successfully.
* An action informing the reducers that the request failed.

**Async Action Creators**

When an action creator returns a function, that function will get executed by the Redux Thunk middleware. This function doesn't need to be pure; it is thus allowed to have side effects, including executing asynchronous API calls. The function can also dispatch actions—like those synchronous actions we defined earlier.

**Thunk middleware isn't the only way to orchestrate asynchronous actions in Redux:**

* You can use redux-promise or redux-promise-middleware to dispatch Promises instead of functions.
* You can use redux-observable to dispatch Observables.
* You can use the redux-saga middleware to build more complex asynchronous actions.
* You can use the redux-pack middleware to dispatch promise-based asynchronous actions.
* You can even write a custom middleware to describe calls to your API.