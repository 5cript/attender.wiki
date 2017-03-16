# class `request_router` 


The request router maps paths to handler functions.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void add_route(std::string const & method,std::string const & path_template,connected_callback const & callback)` | 
`public void add_route(`[`route`](class-route)` const & r)` | 
`public void mount(std::string const & root_path,std::string const & path_template,mount_callback const & callback,mount_option_set const & supported_methods)` | 
`public boost::optional< `[`route`](class-route)` > find_route(`[`request_header`](class-request_header)` const & header) const` | 

## Members


---
#### `public void add_route(std::string const & method,std::string const & path_template,connected_callback const & callback)` 





---
#### `public void add_route(`[`route`](class-route)` const & r)` 





---
#### `public void mount(std::string const & root_path,std::string const & path_template,mount_callback const & callback,mount_option_set const & supported_methods)` 





---
#### `public boost::optional< `[`route`](class-route)` > find_route(`[`request_header`](class-request_header)` const & header) const` 




