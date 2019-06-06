**Wiki Definition:** Mongoose is a cross-platform embedded web server and networking library with functions including TCP, HTTP client and server, WebSocket client and server, MQTT client and broker and much more.

The small size of the software enables any Internet-connected device to function as a web server.[4] Mongoose is available under GPL v2 and commercial licenses.

**Types of Middleware**
Mongoose has 4 types of middleware: document middleware, model middleware, aggregate middleware, and query middleware.

Document middleware is supported for the following document functions. In document middleware functions, this refers to the document.

**validate**

**save**

**remove**

**init** (note: init hooks are synchronous)

Query middleware is supported for the following Model and Query functions. In query middleware functions, this refers to the query.

**count**

**deleteMany**

**deleteOne**

**find**

**findOne**

**findOneAndDelete**

**findOneAndRemove**

**findOneAndUpdate**

**remove**

**update**

**updateOne**

**updateMany**

Aggregate middleware is for MyModel.aggregate(). Aggregate middleware executes when you call exec() on an aggregate object. In aggregate middleware, this refers to the aggregation object.

**aggregate**

Model middleware is supported for the following model functions. In model middleware functions, this refers to the model.

**insertMany**

**All middleware types support pre and post hooks.** 

**Pre** middleware functions are executed one after another, when each middleware calls next.

```
var schema = new Schema(..);
schema.pre('save', function(next) {
  // do stuff
  next();
});
```

**post** middleware are executed after the hooked method and all of its pre middleware have completed.

```
schema.post('init', function(doc) {
  console.log('%s has been initialized from the db', doc._id);
});
```