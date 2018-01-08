# Exception Handling

### Introduction

**Lax** provides an ability to handle all async code using native browser Promises.
Below is an example of a simple action enqueueing to the server with a `.catch()` handler.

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
`.catch()` is a convenient way to handle errors in promise chains. As you can see from the code above, the `.catch()` function accepts a callback argument. This callback can be called in two situations. The first one is - when the server-side action returns an `"ERROR"` state. But in the case when the action state is `"SUCCESS"`, a `.then()` callback will be called. In this situation, the success callback can throw a client-side exception and the `.catch()` callback handles it.

Lax unifies all errors that come to `.catch()` callback functions by a JavaScript standard. It also provides several things specific to Lightning Component.
The structure of an error thrown by Apex controller:
```json
{
  "name": "ApexActionError",
  "message": "The message thrown from Apex controller using AuraHandledException class",
  "entries": [{ "message": "The message thrown from Apex controller using AuraHandledException class"}]
}
```

###### NOTE
When you call a `.getError()` function on `response` from the server, it returns you list of errors. But in most cases, there will be only one error. Lax writes this message to the standard JavaScript error `message` property. But, it also provides an ability to refer to standard errors using an `entities` property.

### Error filtering

Lax provides `.catch()` in two variants:
* _catch-all_ - is similar to the synchronous standard JavaScript `try/catch` functionality (`catch(e) {...}`), it handles all error types
* _catch-specific_ - lets you handle only specific errors (like strong types `try/catch` functionality - `catch(DatabaseException e) {...}`)

#### catch-all
`.catch(function(any error) handler) -> Promise`

Basically, the catch-all exception handler is a shortcut for calling `.then(null, handler)` on the promise. The catch-all handler calls when the server-side action return an `"ERROR"` or `"INCOMPLETE"` state. Also, an exception that happened in a `.then()`-chain will propagate to a nearest `.catch()` handler.

#### catch-specific
```
.catch(
    class ErrorClass|function(any error)|Object predicate...,
    function(any error) handler
) -> Promise
```

This is an enhancement to `.catch()` to provide a filtering to the exception handling like in strong typed languages (Java, C#). Instead of manually checking for the type of an error (`instanceof` or `.name === 'ApexActionError'`), you can specify a list of error types which are available for `.catch()` handler. The `.catch()` handler that first gets appropriate error will be called.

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
* Lax has own error types:
  * `ApexActionError` - the error contains a server-side action response with the `"ERROR"` state
  * `IncompleteActionError` - the error specific to the `"INCOMPLETE"` server-side action state
* There is an ability to register a custom client-side error
* The `.catch()` function can accept multiple types of error (`.catch(TypeError, ReferenceError...`) 

`.catch()` accepts error types when the error constructor has its prototype property equal to `instanceof Error`. Below is simple custom error definition and the usage of it:
```javascript
// define custom error
function MyCustomError() {}
MyCustomError.prototype = Object.create(Error.prototype);
MyCustomError.prototype.constructor = MyCustomError;

// throw new custom error and handle with .catch
component.lax.enqueue('c.save')
  .then(result => {
      throw new MyCustomError();
  })
  .catch(MyCustomError, e => {
      //will end up here now
  });
```

In case you want to use your custom error type in different components, you should create and register it in a root level component or application:
```javascript
// registration in the root:
component.lax.util.registerError(MyCustomError)

// usage in the child components:
const errors = component.lax.errors;
component.lax.enqueue('c.save')
  .then(result => {
      throw new errors.MyCustomError();
  })
  .catch(errors.MyCustomError, e => {
      //will end up here now
  });
```

### Aliases

Lax provides several aliases to simplify the LaxPromise chaining even more.

* **`.error()`** - it incampsulates the logic to assign `ApexActionError` on the `.catch()` handler
* **`.incomplete()`** - is similar to `.error()` but, it incapsulates a `IncompleteActionError` assignment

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