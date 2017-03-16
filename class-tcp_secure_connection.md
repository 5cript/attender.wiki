# class `tcp_secure_connection` 

```
class tcp_secure_connection
  : public attender::tcp_connection_base< boost::asio::ssl::stream< boost::asio::ip::tcp::socket > >
```  

A secure tcp connection.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  explicit tcp_secure_connection(`[`tcp_server_interface`](class-tcp_server_interface)` * parent,ssl_socket_type * socket)` | 
`public inline  ~tcp_secure_connection()` | 
`public virtual void shutdown()` | 
`public ssl_socket_type * get_secure_socket()` | 

## Members


---
#### `public  explicit tcp_secure_connection(`[`tcp_server_interface`](class-tcp_server_interface)` * parent,ssl_socket_type * socket)` 





---
#### `public inline  ~tcp_secure_connection()` 





---
#### `public virtual void shutdown()` 





---
#### `public ssl_socket_type * get_secure_socket()` 




