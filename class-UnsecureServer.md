# class `UnsecureServer` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  UnsecureServer(std::function< void(boost::system::error_code)> const & errorHandler)` | 
`public inline void setupAndStart(std::function< void(`[`http_server`](class-http_server) &)`> const & func)` | 
`public inline std::string url(std::string const & subUrl)` | 
`public template<typename Server>`  <br/>`inline void setupEmpty(Server & server)` | 
`public template<typename Server>`  <br/>`inline void setupHeaderTester(Server & server,std::function< void(`[`request_handler`](class-request_handler) *)`> const & tester)` | 
`public  ~UnsecureServer() = default` | 
`public  UnsecureServer(`[`UnsecureServer`](class-UnsecureServer)` const &) = default` | 
`public `[`UnsecureServer`](class-UnsecureServer)` & operator=(`[`UnsecureServer`](class-UnsecureServer)` const &) = default` | 
`public  UnsecureServer(`[`UnsecureServer`](class-UnsecureServer)` &&) = default` | 
`public `[`UnsecureServer`](class-UnsecureServer)` & operator=(`[`UnsecureServer`](class-UnsecureServer)` &&) = default` | 
`protected `[`managed_io_context](class-managed_io_context)< [thread_pooler`](class-thread_pooler)` > context_` | 
`protected `[`http_server`](class-http_server)` server_` | 
`protected unsigned short port_` | 
`protected `[`attendee::request`](class-attendee::request)` client_` | 
`protected std::condition_variable condVar_` | 
`protected std::mutex condMutex_` | 

## Members


---
#### `public inline  UnsecureServer(std::function< void(boost::system::error_code)> const & errorHandler)` 





---
#### `public inline void setupAndStart(std::function< void(`[`http_server`](class-http_server) &)`> const & func)` 





---
#### `public inline std::string url(std::string const & subUrl)` 





---
#### `public template<typename Server>`  <br/>`inline void setupEmpty(Server & server)` 





---
#### `public template<typename Server>`  <br/>`inline void setupHeaderTester(Server & server,std::function< void(`[`request_handler`](class-request_handler) *)`> const & tester)` 





---
#### `public  ~UnsecureServer() = default` 





---
#### `public  UnsecureServer(`[`UnsecureServer`](class-UnsecureServer)` const &) = default` 





---
#### `public `[`UnsecureServer`](class-UnsecureServer)` & operator=(`[`UnsecureServer`](class-UnsecureServer)` const &) = default` 





---
#### `public  UnsecureServer(`[`UnsecureServer`](class-UnsecureServer)` &&) = default` 





---
#### `public `[`UnsecureServer`](class-UnsecureServer)` & operator=(`[`UnsecureServer`](class-UnsecureServer)` &&) = default` 





---
#### `protected `[`managed_io_context](class-managed_io_context)< [thread_pooler`](class-thread_pooler)` > context_` 





---
#### `protected `[`http_server`](class-http_server)` server_` 





---
#### `protected unsigned short port_` 





---
#### `protected `[`attendee::request`](class-attendee::request)` client_` 





---
#### `protected std::condition_variable condVar_` 





---
#### `protected std::mutex condMutex_` 




