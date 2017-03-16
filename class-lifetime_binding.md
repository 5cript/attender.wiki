# class `lifetime_binding` 


Internal lifetime binder that combines the lifetime of the response and request object.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  lifetime_binding(`[`request_handler`](class-request_handler)` * req,`[`response_handler`](class-response_handler)` * res)` | 
`public  ~lifetime_binding()` | 
`public  lifetime_binding(`[`lifetime_binding`](class-lifetime_binding)` const &) = delete` | 
`public `[`lifetime_binding`](class-lifetime_binding)` & operator=(`[`lifetime_binding`](class-lifetime_binding)` const &) = delete` | 
`public `[`lifetime_binding`](class-lifetime_binding)` & operator=(`[`lifetime_binding`](class-lifetime_binding)` &&) = delete` | 
`public  lifetime_binding(`[`lifetime_binding`](class-lifetime_binding)` &&) = delete` | 
`public `[`request_handler`](class-request_handler)` & get_request_handler()` | 
`public `[`response_handler`](class-response_handler)` & get_response_handler()` | 

## Members


---
#### `public  lifetime_binding(`[`request_handler`](class-request_handler)` * req,`[`response_handler`](class-response_handler)` * res)` 





---
#### `public  ~lifetime_binding()` 





---
#### `public  lifetime_binding(`[`lifetime_binding`](class-lifetime_binding)` const &) = delete` 





---
#### `public `[`lifetime_binding`](class-lifetime_binding)` & operator=(`[`lifetime_binding`](class-lifetime_binding)` const &) = delete` 





---
#### `public `[`lifetime_binding`](class-lifetime_binding)` & operator=(`[`lifetime_binding`](class-lifetime_binding)` &&) = delete` 





---
#### `public  lifetime_binding(`[`lifetime_binding`](class-lifetime_binding)` &&) = delete` 





---
#### `public `[`request_handler`](class-request_handler)` & get_request_handler()` 





---
#### `public `[`response_handler`](class-response_handler)` & get_response_handler()` 




