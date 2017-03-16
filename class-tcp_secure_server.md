# class `tcp_secure_server` 

```
class tcp_secure_server
  : public attender::tcp_basic_server
```  

A secure SSL/TLS server.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  tcp_secure_server(asio::io_service * service,std::unique_ptr< `[`ssl_context_interface`](class-ssl_context_interface)` > context,error_callback on_error,`[`settings`](class-settings)` setting)` | 
`public  ~tcp_secure_server() = default` | 
`protected virtual void do_accept()` | 

## Members


---
#### `public  tcp_secure_server(asio::io_service * service,std::unique_ptr< `[`ssl_context_interface`](class-ssl_context_interface)` > context,error_callback on_error,`[`settings`](class-settings)` setting)` 





---
#### `public  ~tcp_secure_server() = default` 





---
#### `protected virtual void do_accept()` 




