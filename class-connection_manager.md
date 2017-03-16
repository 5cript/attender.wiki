# class `connection_manager` 


The connection manager holds all active connections.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  ~connection_manager()` | 
`public template<typename T,typename SocketT>`  <br/>`inline `[`tcp_connection_interface`](class-tcp_connection_interface)` * create(`[`tcp_server_interface`](class-tcp_server_interface)` * server,SocketT * socket)` | 
`public template<typename T,typename SocketT>`  <br/>`inline `[`tcp_connection_interface`](class-tcp_connection_interface)` * create(`[`tcp_server_interface`](class-tcp_server_interface)` * server,SocketT && socket)` | 
`public void clear()` | 
`public void remove(`[`tcp_connection_interface`](class-tcp_connection_interface)` * connection)` | 

## Members


---
#### `public  ~connection_manager()` 





---
#### `public template<typename T,typename SocketT>`  <br/>`inline `[`tcp_connection_interface`](class-tcp_connection_interface)` * create(`[`tcp_server_interface`](class-tcp_server_interface)` * server,SocketT * socket)` 





---
#### `public template<typename T,typename SocketT>`  <br/>`inline `[`tcp_connection_interface`](class-tcp_connection_interface)` * create(`[`tcp_server_interface`](class-tcp_server_interface)` * server,SocketT && socket)` 





---
#### `public void clear()` 





---
#### `public void remove(`[`tcp_connection_interface`](class-tcp_connection_interface)` * connection)` 




