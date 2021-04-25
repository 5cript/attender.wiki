# class `http_connection` 

```
class http_connection
  : public attender::http_connection_base< asio::ip::tcp::socket >
```  

An unsecure tcp connection.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  explicit http_connection(`[`http_server_interface`](class-http_server_interface)` * parent,boost::asio::ip::tcp::socket && socket,final_callback const & on_timeout)` | 
`public  ~http_connection() = default` | 
`public inline virtual boost::system::error_code wait_write()` | 
`public inline virtual boost::system::error_code wait_read()` | 
`public virtual void shutdown()` | 

## Members


---
#### `public  explicit http_connection(`[`http_server_interface`](class-http_server_interface)` * parent,boost::asio::ip::tcp::socket && socket,final_callback const & on_timeout)` 





---
#### `public  ~http_connection() = default` 





---
#### `public inline virtual boost::system::error_code wait_write()` 





---
#### `public inline virtual boost::system::error_code wait_read()` 





---
#### `public virtual void shutdown()` 




