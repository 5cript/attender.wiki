# class `http_secure_connection` 

```
class http_secure_connection
  : public attender::http_connection_base< boost::asio::ssl::stream< boost::asio::ip::tcp::socket > >
```  

A secure tcp connection.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  explicit http_secure_connection(`[`http_server_interface`](class-http_server_interface)` * parent,ssl_socket_type * socket,final_callback const & on_timeout)` | 
`public inline  ~http_secure_connection()` | 
`public inline virtual boost::system::error_code wait_write()` | 
`public inline virtual boost::system::error_code wait_read()` | 
`public virtual void shutdown()` | 
`public ssl_socket_type * get_secure_socket()` | 

## Members


---
#### `public  explicit http_secure_connection(`[`http_server_interface`](class-http_server_interface)` * parent,ssl_socket_type * socket,final_callback const & on_timeout)` 





---
#### `public inline  ~http_secure_connection()` 





---
#### `public inline virtual boost::system::error_code wait_write()` 





---
#### `public inline virtual boost::system::error_code wait_read()` 





---
#### `public virtual void shutdown()` 





---
#### `public ssl_socket_type * get_secure_socket()` 




