# class `tcp_connection` 

```
class tcp_connection
  : public attender::tcp_connection_base< asio::ip::tcp::socket >
```  

An unsecure tcp connection.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  explicit tcp_connection(`[`tcp_server_interface`](class-tcp_server_interface)` * parent,boost::asio::ip::tcp::socket && socket)` | 
`public  ~tcp_connection() = default` | 
`public virtual void shutdown()` | 

## Members


---
#### `public  explicit tcp_connection(`[`tcp_server_interface`](class-tcp_server_interface)` * parent,boost::asio::ip::tcp::socket && socket)` 





---
#### `public  ~tcp_connection() = default` 





---
#### `public virtual void shutdown()` 




