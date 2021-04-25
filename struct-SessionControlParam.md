# struct `SessionControlParam` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::unique_ptr< `[`session_storage_interface`](class-session_storage_interface)` > && session_storage` | 
`public std::unique_ptr< `[`authorizer_interface`](class-authorizer_interface)` > && authorizer` | 
`public std::string const  & id_cookie_key` | 
`public bool allowOptionsUnauthorized` | 
`public `[`cookie`](class-cookie)` const  & cookie_base` | 
`public std::function< void(`[`request_handler](class-request_handler) *, [response_handler`](class-response_handler) *)`> authorization_conditioner` | 
`public bool disable_automatic_authentication` | 
`public std::string authentication_path` | 

## Members


---
#### `public std::unique_ptr< `[`session_storage_interface`](class-session_storage_interface)` > && session_storage` 





---
#### `public std::unique_ptr< `[`authorizer_interface`](class-authorizer_interface)` > && authorizer` 





---
#### `public std::string const  & id_cookie_key` 





---
#### `public bool allowOptionsUnauthorized` 





---
#### `public `[`cookie`](class-cookie)` const  & cookie_base` 





---
#### `public std::function< void(`[`request_handler](class-request_handler) *, [response_handler`](class-response_handler) *)`> authorization_conditioner` 





---
#### `public bool disable_automatic_authentication` 





---
#### `public std::string authentication_path` 




