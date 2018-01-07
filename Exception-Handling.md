# Exception Handling

### Introduction

**Lax** provides an ability to handle all async code using native browser Promises.
Below is an example of simple action enqueueing to the server with `.catch()` handler

```javascript
component.lax.enqueue('c.save')
  .then(result => {
    // handle "SUCCESS" save result
    // throw new Error('Custom client side exception');
  })
  .catch(e => {
    // handle "ERROR" save result OR an error that can be thrown by .then() callback
    console.error(e);
  });
```
`.catch()` is a convenient way for handling errors in promise chains. As you can see from the code above, `.catch()` function accepts callback argument. This callback can be called in two situations. The first one is - when the server-side action return `"ERROR"` state. But in case when action state is `"SUCCESS"` `.then()` callback will be called. It this situation success callback can throw client-side exception and `.catch()` callback handles it.

Lax unifies all errors that come to `.catch()` callback functions with JavaScript standard. It also provides several things specific to Lightning Component.
The structure of an error thrown by Apex controller:
```json
{
  "name": "ApexActionError",
  "message": "The message thrown from Apex controller using AuraHandledException class",
  "entries": [{ "message": "The message thrown from Apex controller using AuraHandledException class"}]
}
```

###### NOTE
When you call `.getError()` function on `response` from the server, it returns you list of errors. But in most cases, there will be only one error. Lax writes this message to the standard JavaScript error `message` property. But, it also provides an ability to refer to standard errors using `entities` property.

### Error filtering

Lax provide `.catch()` in two variants:
* _catch-all_ - is similar to the synchronous standard JavaScript `try/catch` functionality (`catch(e) {...}`), it handles all error types
* _catch-specific_ - lets you only handle specific errors (like strong types `try/catch` functionality - `catch(DatabaseException e) {...}`)

#### catch-all
`.catch(function(any error) handler) -> Promise`

Basically, the catch-all exception handler is a shortcut for calling `.then(null, handler)` on the promise. The catch-all handler calls when the server-side action return `"ERROR"` or `"INCOMPLETE"` state. Also, any exception happening in a `.then()`-chain will propagate to a nearest `.catch()` handler.

#### catch-specific
```
.catch(
    class ErrorClass|function(any error)|Object predicate...,
    function(any error) handler
) -> Promise
```

This is an enhancement to `.catch()` to provide filtering to exception handling like in strong typed languages (Java, C#). Instead if manually checking for the type of an error (`instanceof` or `.name === 'ApexActionError'`), you can specify a list of error types which are available for `.catch()` handler. The `.catch()` handler that first gets appropriate error will be called.

Example:

```javascript
const errors = component.lax.errors;
component.lax.enqueue('c.save')
  .then(result => {
    // handle "SUCCESS" save result
  })
  .catch(errors.ApexActionError, e => {
    // handle "ERROR" save result
  })
  .catch(errors.IncompleteActionError, e => {
    // handle "INCOMPLETE" save result
  })
  .catch(TypeError, ReferenceError, e => {
    // handle client-side programmer error
  })
  .catch(e => {
    // handle any unexpected error
  })
```
###### NOTE
* Lax has its own custom error types:
  * `ApexActionError` - the error contains server-side action response with `"ERROR"` state
  * `IncompleteActionError` - the error specific to `"INCOMPLETE"` server-side action state
* There is an ability to register custom client-side error
* `.catch()` function accepts multiple error types (`.catch(TypeError, ReferenceError...`) 

`.catch()` consider types when the constructor has its .prototype` property be `instanceof Error`. Below is an example of simple custom error definition:
```javascript
function MyCustomError() {}
MyCustomError.prototype = Object.create(Error.prototype);
MyCustomError.prototype.constructor = MyCustomError;
```

And the usage is:
```javascript
component.lax.enqueue('c.save')
  .then(result => {
      throw new MyCustomError();
  })
  .catch(MyCustomError, e => {
      //will end up here now
  });
```

In case you what to use created error type in different components, you should register it in the root level component or application:
```javascript
// registration in the root:
component.lax.util.registerError(MyCustomError)

// usage in the child components:
const errors = component.lax.errors;
component.lax.enqueue('c.save')
  .then(result => {
      throw new MyCustomError();
  })
  .catch(errors.MyCustomError, e => {
      //will end up here now
  });
```

### Aliases

Lax provides several aliases to simplify LaxPromise chaining even more.

* **`.error()`** - it incampsulates the logic to assign `ApexActionError` on the `.catch()` handler
* **`.incomplete()`** - is similar to `.error()` but, in incapsulate `IncompleteActionError` assignment

Example:
```javascript
component.lax.enqueue('c.save')
  .then(result => {
    // handle "SUCCESS" save result
  })
  .error(e => {
    // handle "ERROR" save result
    // e.name === "ApexActionError"
  })
  .incomplete(e => {
    // handle "INCOMPLETE" save result
    // e.name === "IncompleteActionError"
  });
```

## Resources
* [Returning Errors from an Apex Server-Side Controller](https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/controllers_server_apex_custom_errors.htm)
* [Action States](https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/controllers_server_actions_states.htm)
* [Error Handling Best Practices for Lightning and Apex](https://developer.salesforce.com/blogs/2017/09/error-handling-best-practices-lightning-apex.html) - Philippe Ozil