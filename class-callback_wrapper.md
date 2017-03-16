# class `callback_wrapper` 


The callback wrapper provides javascript promise like .[then()](class-then()).[except()](class-except()) syntax.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  callback_wrapper()` | 
`public template<typename FunctionT>`  <br/>`inline `[`callback_wrapper`](class-callback_wrapper)` & then(FunctionT const & f)` | Sets a continuation function.
`public template<typename FunctionT>`  <br/>`inline `[`callback_wrapper`](class-callback_wrapper)` & then(FunctionT && f)` | Sets a continuation function.
`public template<typename FunctionT>`  <br/>`inline `[`callback_wrapper`](class-callback_wrapper)` & except(FunctionT const & f)` | Sets an error callback.
`public template<typename FunctionT>`  <br/>`inline `[`callback_wrapper`](class-callback_wrapper)` & except(FunctionT && f)` | Sets an error callback.
`public inline void fullfill()` | Fullfill the "promise-like" callback wrapper.
`public inline void error(boost::system::error_code const & ec)` | Same as fullfill, but instead of calling the continuation function, it will call the error handler function with the ec.

## Members


---
#### `public inline  callback_wrapper()` 





---
#### `public template<typename FunctionT>`  <br/>`inline `[`callback_wrapper`](class-callback_wrapper)` & then(FunctionT const & f)` 

Sets a continuation function.



---
#### `public template<typename FunctionT>`  <br/>`inline `[`callback_wrapper`](class-callback_wrapper)` & then(FunctionT && f)` 

Sets a continuation function.



---
#### `public template<typename FunctionT>`  <br/>`inline `[`callback_wrapper`](class-callback_wrapper)` & except(FunctionT const & f)` 

Sets an error callback.



---
#### `public template<typename FunctionT>`  <br/>`inline `[`callback_wrapper`](class-callback_wrapper)` & except(FunctionT && f)` 

Sets an error callback.



---
#### `public inline void fullfill()` 

Fullfill the "promise-like" callback wrapper.

Will either call func_ or set a flag, that then calls the function immediately.

---
#### `public inline void error(boost::system::error_code const & ec)` 

Same as fullfill, but instead of calling the continuation function, it will call the error handler function with the ec.


