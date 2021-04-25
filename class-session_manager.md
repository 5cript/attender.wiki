# class `session_manager` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  session_manager(std::unique_ptr< `[`session_storage_interface`](class-session_storage_interface)` > session_storage)` | 
`public template<typename SessionT>`  <br/>`inline session_state load_session(std::string const & session_cookie_name,SessionT * session,`[`request_handler`](class-request_handler)` * req)` | 
`public template<typename SessionT>`  <br/>`inline session_state load_session(std::string const & id,SessionT * session)` | 
`public template<typename SessionT>`  <br/>`inline SessionT make_session()` | 
`public inline std::string make_session()` | 
`public template<typename SessionT>`  <br/>`inline void save_session(SessionT const & session)` | 
`public template<typename SessionT>`  <br/>`inline void save_session(boost::optional< SessionT > const & session)` | 
`public template<typename SessionT>`  <br/>`inline void terminate_session(SessionT const & session)` | 
`public template<typename SessionT>`  <br/>`inline void terminate_session(boost::optional< SessionT > const & session)` | 
`public template<typename SessionStorageT>`  <br/>`inline SessionStorageT * get_storage()` | 

## Members


---
#### `public  session_manager(std::unique_ptr< `[`session_storage_interface`](class-session_storage_interface)` > session_storage)` 





---
#### `public template<typename SessionT>`  <br/>`inline session_state load_session(std::string const & session_cookie_name,SessionT * session,`[`request_handler`](class-request_handler)` * req)` 





---
#### `public template<typename SessionT>`  <br/>`inline session_state load_session(std::string const & id,SessionT * session)` 





---
#### `public template<typename SessionT>`  <br/>`inline SessionT make_session()` 





---
#### `public inline std::string make_session()` 





---
#### `public template<typename SessionT>`  <br/>`inline void save_session(SessionT const & session)` 





---
#### `public template<typename SessionT>`  <br/>`inline void save_session(boost::optional< SessionT > const & session)` 





---
#### `public template<typename SessionT>`  <br/>`inline void terminate_session(SessionT const & session)` 





---
#### `public template<typename SessionT>`  <br/>`inline void terminate_session(boost::optional< SessionT > const & session)` 





---
#### `public template<typename SessionStorageT>`  <br/>`inline SessionStorageT * get_storage()` 




