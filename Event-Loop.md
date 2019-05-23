When talking about the event loop you first need to know a couple definitions.
**Heap** Objects are allocated in a heap which is just a name to denote a large mostly unstructured region of memory.
_and_
**Call Stack** JS can only do one thing at a time in the order it got it in it records where we are in the current list of operations.
_and_
**Task Queue** A JavaScript runtime uses a message queue, which is a list of messages to be processed. Each message has an associated function which gets called in order to handle the message.

So what happens is that:

The JS starts handling the messages on the queue, starting with the oldest one. To do so, the message is removed from the queue and its corresponding function is called with the message as an input parameter. As always, calling a function creates a new stack for that function's use.

The processing of functions continues until the stack is once again empty; then the event loop will process the next message in the queue and so on and so on.

So it goes ---> Function call or do something ---> task queue ---> Stack ---> gets run ---> ready for next operation