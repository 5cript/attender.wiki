# namespace `attender`



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`namespace `[``config``](#namespaceattender_1_1config)    | 
`namespace `[``internal``](#namespaceattender_1_1internal)    | 
`class `[``async_model``](#classattender_1_1async__model)    | 
`class `[``callback_wrapper``](#classattender_1_1callback__wrapper)    | 
`class `[``connection_manager``](#classattender_1_1connection__manager)    | 
`class `[``cookie``](#classattender_1_1cookie)    | 
`class `[``date``](#classattender_1_1date)    | 
`class `[``lifetime_binding``](#classattender_1_1lifetime__binding)    | 
`class `[``managed_io_context``](#classattender_1_1managed__io__context)    | 
`class `[``memory_session_storage``](#classattender_1_1memory__session__storage)    | 
`class `[``mount_response``](#classattender_1_1mount__response)    | 
`class `[``path_part``](#classattender_1_1path__part)    | 
`class `[``request_handler``](#classattender_1_1request__handler)    | 
`class `[``request_header``](#classattender_1_1request__header)    | 
`class `[``request_parser``](#classattender_1_1request__parser)    | 
`class `[``request_router``](#classattender_1_1request__router)    | 
`class `[``response_handler``](#classattender_1_1response__handler)    | 
`class `[``response_header``](#classattender_1_1response__header)    | 
`class `[``route``](#classattender_1_1route)    | 
`class `[``session``](#classattender_1_1session)    | 
`class `[``session_cookie_generator_interface``](#classattender_1_1session__cookie__generator__interface)    | 
`class `[``session_data``](#classattender_1_1session__data)    | 
`class `[``session_manager``](#classattender_1_1session__manager)    | 
`class `[``session_storage_interface``](#classattender_1_1session__storage__interface)    | 
`class `[``ssl_context_interface``](#classattender_1_1ssl__context__interface)    | 
`class `[``ssl_example_context``](#classattender_1_1ssl__example__context)    | This is an example implementation for an ssl context, that uses server certificates, but no client certificates.
`class `[``tcp_basic_server``](#classattender_1_1tcp__basic__server)    | 
`class `[``tcp_connection``](#classattender_1_1tcp__connection)    | 
`class `[``tcp_connection_base``](#classattender_1_1tcp__connection__base)    | 
`class `[``tcp_connection_interface``](#classattender_1_1tcp__connection__interface)    | 
`class `[``tcp_read_sink``](#classattender_1_1tcp__read__sink)    | 
`class `[``tcp_secure_connection``](#classattender_1_1tcp__secure__connection)    | 
`class `[``tcp_secure_server``](#classattender_1_1tcp__secure__server)    | 
`class `[``tcp_server``](#classattender_1_1tcp__server)    | 
`class `[``tcp_server_interface``](#classattender_1_1tcp__server__interface)    | 
`class `[``tcp_stream_device``](#classattender_1_1tcp__stream__device)    | 
`class `[``tcp_stream_sink``](#classattender_1_1tcp__stream__sink)    | 
`class `[``tcp_string_sink``](#classattender_1_1tcp__string__sink)    | 
`class `[``thread_pooler``](#classattender_1_1thread__pooler)    | 
`class `[``uuid_session_cookie_generator``](#classattender_1_1uuid__session__cookie__generator)    | 
`struct `[``header_limitations_error``](#structattender_1_1header__limitations__error)    | 
`struct `[``request_header_intermediate``](#structattender_1_1request__header__intermediate)    | 
`struct `[``settings``](#structattender_1_1settings)    | 
`struct `[``stream_keeper``](#structattender_1_1stream__keeper)    | 
`struct `[``uuid_generator``](#structattender_1_1uuid__generator)    | 
# namespace `config`



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
# namespace `internal`



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
---

# class `async_model` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual  ~async_model() = default` | Every model has to be tore down on destruction.
`public  async_model() = default` | 
`public  async_model(`[`async_model`](#classattender_1_1async__model)` const &) = delete` | 
`public `[`async_model`](#classattender_1_1async__model)` & operator=(`[`async_model`](#classattender_1_1async__model)` const &) = delete` | 
`public void setup()` | 
`public void teardown()` | 
`protected void setup_impl()` | Setups the [async_model](#classattender_1_1async__model).
`protected void teardown_impl()` | Tears down the internals.

## Members

#### `public virtual  ~async_model() = default` 

Every model has to be tore down on destruction.



#### `public  async_model() = default` 





#### `public  async_model(`[`async_model`](#classattender_1_1async__model)` const &) = delete` 





#### `public `[`async_model`](#classattender_1_1async__model)` & operator=(`[`async_model`](#classattender_1_1async__model)` const &) = delete` 





#### `public void setup()` 





#### `public void teardown()` 





#### `protected void setup_impl()` 

Setups the [async_model](#classattender_1_1async__model).

Must be overridden by the deriving class. The subclass can decide to call this by default on construction. There may be instances however, where setup on construction is undesirable, or impossible.

#### `protected void teardown_impl()` 

Tears down the internals.



---

# class `callback_wrapper` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  callback_wrapper()` | 
`public template<typename FunctionT>`  <br/>`inline `[`callback_wrapper`](#classattender_1_1callback__wrapper)` & then(FunctionT const & f)` | Sets a continuation function.
`public template<typename FunctionT>`  <br/>`inline `[`callback_wrapper`](#classattender_1_1callback__wrapper)` & then(FunctionT && f)` | Sets a continuation function.
`public template<typename FunctionT>`  <br/>`inline `[`callback_wrapper`](#classattender_1_1callback__wrapper)` & except(FunctionT const & f)` | Sets an error callback.
`public template<typename FunctionT>`  <br/>`inline `[`callback_wrapper`](#classattender_1_1callback__wrapper)` & except(FunctionT && f)` | Sets an error callback.
`public inline void fullfill()` | Fullfill the "promise-like" callback wrapper.
`public inline void error(boost::system::error_code const & ec)` | Same as fullfill, but instead of calling the continuation function, it will call the error handler function with the ec.

## Members

#### `public inline  callback_wrapper()` 





#### `public template<typename FunctionT>`  <br/>`inline `[`callback_wrapper`](#classattender_1_1callback__wrapper)` & then(FunctionT const & f)` 

Sets a continuation function.



#### `public template<typename FunctionT>`  <br/>`inline `[`callback_wrapper`](#classattender_1_1callback__wrapper)` & then(FunctionT && f)` 

Sets a continuation function.



#### `public template<typename FunctionT>`  <br/>`inline `[`callback_wrapper`](#classattender_1_1callback__wrapper)` & except(FunctionT const & f)` 

Sets an error callback.



#### `public template<typename FunctionT>`  <br/>`inline `[`callback_wrapper`](#classattender_1_1callback__wrapper)` & except(FunctionT && f)` 

Sets an error callback.



#### `public inline void fullfill()` 

Fullfill the "promise-like" callback wrapper.

Will either call func_ or set a flag, that then calls the function immediately.

#### `public inline void error(boost::system::error_code const & ec)` 

Same as fullfill, but instead of calling the continuation function, it will call the error handler function with the ec.



---

# class `connection_manager` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  ~connection_manager()` | 
`public template<typename T,typename SocketT>`  <br/>`inline `[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * create(`[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * server,SocketT * socket)` | 
`public template<typename T,typename SocketT>`  <br/>`inline `[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * create(`[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * server,SocketT && socket)` | 
`public void clear()` | 
`public void remove(`[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * connection)` | 

## Members

#### `public  ~connection_manager()` 





#### `public template<typename T,typename SocketT>`  <br/>`inline `[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * create(`[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * server,SocketT * socket)` 





#### `public template<typename T,typename SocketT>`  <br/>`inline `[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * create(`[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * server,SocketT && socket)` 





#### `public void clear()` 





#### `public void remove(`[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * connection)` 





---

# class `cookie` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  explicit cookie()` | Creates a fresh session cookie.
`public  explicit cookie(std::string const & name,std::string const & value)` | Create a cookie, setting only name and value.
`public `[`cookie`](#classattender_1_1cookie)` & set_name(std::string const & name)` | Set cookie name.
`public `[`cookie`](#classattender_1_1cookie)` & set_value(std::string const & value)` | Set cookie value.
`public `[`cookie`](#classattender_1_1cookie)` & set_expiry(`[`date`](#classattender_1_1date)` const & expires)` | Set cookie expiration date.
`public `[`cookie`](#classattender_1_1cookie)` & make_session_cookie()` | Removes the expiration date.
`public `[`cookie`](#classattender_1_1cookie)` & set_secure(bool secure)` | Set whether or not the cookie shall be a secure cookie.
`public `[`cookie`](#classattender_1_1cookie)` & set_http_only(bool http_only)` | Set whether or not, the cookie shall be accessible by scripting languages.
`public `[`cookie`](#classattender_1_1cookie)` & set_domain(std::string const & domain)` | Set the Domain attribute of the cookie.
`public `[`cookie`](#classattender_1_1cookie)` & set_path(std::string const & path)` | Set the path on which the cookie shall be accessible from.
`public `[`cookie`](#classattender_1_1cookie)` & set_max_age(uint64_t age)` | Set the path on which the cookie shall be accessible from.
`public std::string get_name() const` | Returns the cookie name.
`public std::string get_value() const` | Returns the cookie value.
`public bool is_secure() const` | Returns whether the cookie is secure or not.
`public bool is_http_only() const` | Returns whether the cookie is "HttpOnly" or not.
`public std::string get_path() const` | Returns the path attribution.
`public std::string get_domain() const` | Returns the domain attribution.
`public uint64_t get_max_age() const` | Get the maximum age of the cookie.
`public std::string to_set_cookie_string() const` | Creates a set cookie string.

## Members

#### `public  explicit cookie()` 

Creates a fresh session cookie.



#### `public  explicit cookie(std::string const & name,std::string const & value)` 

Create a cookie, setting only name and value.



#### `public `[`cookie`](#classattender_1_1cookie)` & set_name(std::string const & name)` 

Set cookie name.



#### `public `[`cookie`](#classattender_1_1cookie)` & set_value(std::string const & value)` 

Set cookie value.



#### `public `[`cookie`](#classattender_1_1cookie)` & set_expiry(`[`date`](#classattender_1_1date)` const & expires)` 

Set cookie expiration date.



#### `public `[`cookie`](#classattender_1_1cookie)` & make_session_cookie()` 

Removes the expiration date.

All cookies are session cookies after creation, so no need to call this for fresh cookies.

#### `public `[`cookie`](#classattender_1_1cookie)` & set_secure(bool secure)` 

Set whether or not the cookie shall be a secure cookie.

#### Parameters
* `secure` The cookie will only be used over HTTPS if true.

#### `public `[`cookie`](#classattender_1_1cookie)` & set_http_only(bool http_only)` 

Set whether or not, the cookie shall be accessible by scripting languages.

This feature implemented by some browsers reduces XSS vulnerability.


#### Parameters
* `http_only` The cookie will not be accessible by JavaScript etc when true.

#### `public `[`cookie`](#classattender_1_1cookie)` & set_domain(std::string const & domain)` 

Set the Domain attribute of the cookie.



#### `public `[`cookie`](#classattender_1_1cookie)` & set_path(std::string const & path)` 

Set the path on which the cookie shall be accessible from.



#### `public `[`cookie`](#classattender_1_1cookie)` & set_max_age(uint64_t age)` 

Set the path on which the cookie shall be accessible from.



#### `public std::string get_name() const` 

Returns the cookie name.



#### `public std::string get_value() const` 

Returns the cookie value.



#### `public bool is_secure() const` 

Returns whether the cookie is secure or not.



#### `public bool is_http_only() const` 

Returns whether the cookie is "HttpOnly" or not.



#### `public std::string get_path() const` 

Returns the path attribution.



#### `public std::string get_domain() const` 

Returns the domain attribution.



#### `public uint64_t get_max_age() const` 

Get the maximum age of the cookie.



#### `public std::string to_set_cookie_string() const` 

Creates a set cookie string.



---

# class `date` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  date(std::chrono::system_clock::time_point time_point)` | Creates a time date object from a specific time point.
`public  date()` | Creates a time date object from "system_clock::now".
`public std::chrono::system_clock::time_point & get_time_point()` | Returns a reference to the contained time point.
`public std::string to_gmt_string() const` | Converts the contained time point to a time format representation specified in RFC 2616 Section 3.3.1.

## Members

#### `public  date(std::chrono::system_clock::time_point time_point)` 

Creates a time date object from a specific time point.



#### `public  date()` 

Creates a time date object from "system_clock::now".



#### `public std::chrono::system_clock::time_point & get_time_point()` 

Returns a reference to the contained time point.

Meant to be modified using STL means and ways. No need to reimplement the stuff here.

#### `public std::string to_gmt_string() const` 

Converts the contained time point to a time format representation specified in RFC 2616 Section 3.3.1.



---

# class `lifetime_binding` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  lifetime_binding(`[`request_handler`](#classattender_1_1request__handler)` * req,`[`response_handler`](#classattender_1_1response__handler)` * res)` | 
`public  ~lifetime_binding()` | 
`public  lifetime_binding(`[`lifetime_binding`](#classattender_1_1lifetime__binding)` const &) = delete` | 
`public `[`lifetime_binding`](#classattender_1_1lifetime__binding)` & operator=(`[`lifetime_binding`](#classattender_1_1lifetime__binding)` const &) = delete` | 
`public `[`lifetime_binding`](#classattender_1_1lifetime__binding)` & operator=(`[`lifetime_binding`](#classattender_1_1lifetime__binding)` &&) = delete` | 
`public  lifetime_binding(`[`lifetime_binding`](#classattender_1_1lifetime__binding)` &&) = delete` | 
`public `[`request_handler`](#classattender_1_1request__handler)` & get_request_handler()` | 
`public `[`response_handler`](#classattender_1_1response__handler)` & get_response_handler()` | 

## Members

#### `public  lifetime_binding(`[`request_handler`](#classattender_1_1request__handler)` * req,`[`response_handler`](#classattender_1_1response__handler)` * res)` 





#### `public  ~lifetime_binding()` 





#### `public  lifetime_binding(`[`lifetime_binding`](#classattender_1_1lifetime__binding)` const &) = delete` 





#### `public `[`lifetime_binding`](#classattender_1_1lifetime__binding)` & operator=(`[`lifetime_binding`](#classattender_1_1lifetime__binding)` const &) = delete` 





#### `public `[`lifetime_binding`](#classattender_1_1lifetime__binding)` & operator=(`[`lifetime_binding`](#classattender_1_1lifetime__binding)` &&) = delete` 





#### `public  lifetime_binding(`[`lifetime_binding`](#classattender_1_1lifetime__binding)` &&) = delete` 





#### `public `[`request_handler`](#classattender_1_1request__handler)` & get_request_handler()` 





#### `public `[`response_handler`](#classattender_1_1response__handler)` & get_response_handler()` 





---

# class `managed_io_context` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline constexpr managed_io_context()` | 
`public inline constexpr asio::io_service * get_io_service() noexcept` | Returns the encapsulated io_service, for use.
`public  managed_io_context(const `[`managed_io_context`](#classattender_1_1managed__io__context)` &) = delete` | 
`public `[`managed_io_context`](#classattender_1_1managed__io__context)` & operator=(const `[`managed_io_context`](#classattender_1_1managed__io__context)` &) = delete` | 

## Members

#### `public inline constexpr managed_io_context()` 





#### `public inline constexpr asio::io_service * get_io_service() noexcept` 

Returns the encapsulated io_service, for use.

The [managed_io_context](#classattender_1_1managed__io__context) does not get transferred to anything else ever, its just there to combine the io_service with some work / workers. As boost::asio supports thread pools, coroutines, etc.

#### `public  managed_io_context(const `[`managed_io_context`](#classattender_1_1managed__io__context)` &) = delete` 





#### `public `[`managed_io_context`](#classattender_1_1managed__io__context)` & operator=(const `[`managed_io_context`](#classattender_1_1managed__io__context)` &) = delete` 





---

# class `memory_session_storage` 

```
class memory_session_storage
  : public attender::session_storage_interface
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline virtual void clear()` | Clears all sessions from the storage.
`public inline virtual uint64_t size()` | Returns the amount of session in the session storage.
`public inline virtual std::string create_session()` | Create a session and return the id.
`public inline virtual void delete_session(std::string const & id)` | Used to kill a specific session.
`public inline virtual bool get_session(std::string const & id,`[`session`](#classattender_1_1session)` & session)` | Get a session from the storage.
`public inline virtual bool set_session(std::string const & id,`[`session`](#classattender_1_1session)` const & session)` | Get a session from the storage.

## Members

#### `public inline virtual void clear()` 

Clears all sessions from the storage.



#### `public inline virtual uint64_t size()` 

Returns the amount of session in the session storage.

> Imlementation might be slow! Do not abuse.

#### `public inline virtual std::string create_session()` 

Create a session and return the id.

DO NOT USE AUTOINCREMENT IDs.

#### `public inline virtual void delete_session(std::string const & id)` 

Used to kill a specific session.



#### `public inline virtual bool get_session(std::string const & id,`[`session`](#classattender_1_1session)` & session)` 

Get a session from the storage.

#### Parameters
* `id` The session id. 


* `data` [out] Some sort of session. 





#### Returns
Returns whether the session exists or not.

#### `public inline virtual bool set_session(std::string const & id,`[`session`](#classattender_1_1session)` const & session)` 

Get a session from the storage.

#### Parameters
* `id` The session id. 


* `data` Some sort of session. 





#### Returns
Returns whether the session exists or not.

---

# class `mount_response` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`mount_response`](#classattender_1_1mount__response)` & append(std::string const & field,std::string const & value)` | Appends the specified value to the HTTP response header field.
`public `[`mount_response`](#classattender_1_1mount__response)` & set(std::string const & field,std::string const & value)` | Sets the response�s HTTP header field to value.
`public `[`mount_response`](#classattender_1_1mount__response)` & try_set(std::string const & field,std::string const & value)` | Sets the response�s HTTP header field to value, if not set.
`public void to_response(`[`response_handler`](#classattender_1_1response__handler)` & res) const` | 

## Members

#### `public `[`mount_response`](#classattender_1_1mount__response)` & append(std::string const & field,std::string const & value)` 

Appends the specified value to the HTTP response header field.

If the header is not already set, it creates the header with the specified value.


#### Parameters
* `field` A header field identifier, such as "Warning" or "Link" 


* `value` A value that is to be appended.





#### Returns
*this for chaining.

#### `public `[`mount_response`](#classattender_1_1mount__response)` & set(std::string const & field,std::string const & value)` 

Sets the response�s HTTP header field to value.

#### Parameters
* `field` A header field identifier, such as "Warning" or "Link" 


* `value` A value that is to be appended.





#### Returns
*this for chaining.

#### `public `[`mount_response`](#classattender_1_1mount__response)` & try_set(std::string const & field,std::string const & value)` 

Sets the response�s HTTP header field to value, if not set.

#### Parameters
* `field` A header field identifier, such as "Warning" or "Link" 


* `value` A value that is to be appended.





#### Returns
*this for chaining.

#### `public void to_response(`[`response_handler`](#classattender_1_1response__handler)` & res) const` 





---

# class `path_part` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  path_part(std::string const & part)` | 
`public bool is_parameter() const` | 
`public std::string get_template() const` | 
`public std::regex get_pattern() const` | 
`public bool matches(std::string const & str) const` | 

## Members

#### `public  path_part(std::string const & part)` 





#### `public bool is_parameter() const` 





#### `public std::string get_template() const` 





#### `public std::regex get_pattern() const` 





#### `public bool matches(std::string const & str) const` 





---

# class `request_handler` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  explicit request_handler(`[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * connection) noexcept` | 
`public  ~request_handler()` | 
`public `[`request_header`](#classattender_1_1request__header)` get_header() const` | Returns the request header.
`public `[`callback_wrapper`](#classattender_1_1callback__wrapper)` & read_body(std::ostream & stream,uint64_t max)` | Reads tcp-stream contents to the provided sink (in this case an ostream).
`public `[`callback_wrapper`](#classattender_1_1callback__wrapper)` & read_body(std::string & str,uint64_t max)` | Reads tcp-stream contents to the provided sink (in this case a string).
`public uint64_t get_read_amount() const` | Returns the amount of total bytes read in the last read call that was issued.
`public std::string hostname() const` | Contains the hostname derived from the Host HTTP header.
`public std::string ip() const` | Contains the remote IP address of the request.
`public std::string method() const` | Returns a string corresponding to the HTTP method of the request: GET, POST, PUT, and so on.
`public std::string url() const` | Returns the original request url.
`public std::string param(std::string const & key) const` | Returns parsed path parameters by key.
`public std::string path() const` | Contains the path part of the request URL.
`public std::string protocol() const` | Returns the underlying protocol.
`public boost::optional< std::string > query(std::string const & key) const` | Retrieves a query value for a given key.
`public bool secure() const` | Will return whether this is an encrypted connection or not.
`public boost::optional< std::string > get_header_field(std::string const & key) const` | Returns a header field from the request header.
`public boost::optional< std::string > get_cookie_value(std::string const & name) const` | Returns a cookie field from the request header.

## Members

#### `public  explicit request_handler(`[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * connection) noexcept` 





#### `public  ~request_handler()` 





#### `public `[`request_header`](#classattender_1_1request__header)` get_header() const` 

Returns the request header.

#### Returns
A http request header.

#### `public `[`callback_wrapper`](#classattender_1_1callback__wrapper)` & read_body(std::ostream & stream,uint64_t max)` 

Reads tcp-stream contents to the provided sink (in this case an ostream).

This stream must be kept alive until the read operation finishes and fullfill or except is called.

Do not start multiple read operations at the same time! This will crash you!


#### Parameters
* `stream` A stream to write to. This stream must survive until fullfill or except. 


* `max` The maximum amount of bytes to read. If max = 0, there is no limit.

#### `public `[`callback_wrapper`](#classattender_1_1callback__wrapper)` & read_body(std::string & str,uint64_t max)` 

Reads tcp-stream contents to the provided sink (in this case a string).

This stream must be kept alive until the read operation finishes and fullfill or except is called.

Do not start multiple read operations at the same time! This will crash you!


#### Parameters
* `str` A string to write to. This stream must survive until fullfill or except. 


* `max` The maximum amount of bytes to read. If max = 0, there is no limit.

#### `public uint64_t get_read_amount() const` 

Returns the amount of total bytes read in the last read call that was issued.



#### `public std::string hostname() const` 

Contains the hostname derived from the Host HTTP header.

When the trust proxy setting does not evaluate to false, this property will instead have the value of the X-Forwarded-Host header field. This header can be set by the client or by the proxy.


#### Returns
Returns host name from header.

#### `public std::string ip() const` 

Contains the remote IP address of the request.

This ip is taken from the system.


#### Returns
remote ip.

#### `public std::string method() const` 

Returns a string corresponding to the HTTP method of the request: GET, POST, PUT, and so on.

#### Returns
request method / verb.

#### `public std::string url() const` 

Returns the original request url.

#### Returns
request url.

#### `public std::string param(std::string const & key) const` 

Returns parsed path parameters by key.

e.g.: /api/:param1/:param2, :param1 and :param2 are the parameters.


#### Parameters
* `key` A path parameter key. Leading colon can be omitted.





#### Returns
Returns the path part that contains the key.

#### `public std::string path() const` 

Contains the path part of the request URL.

#### Returns
Returns a path, such as /api/path

#### `public std::string protocol() const` 

Returns the underlying protocol.

Will allways be 'http', unless TLS is used, in which case it will be 'https'

#### `public boost::optional< std::string > query(std::string const & key) const` 

Retrieves a query value for a given key.



#### `public bool secure() const` 

Will return whether this is an encrypted connection or not.



#### `public boost::optional< std::string > get_header_field(std::string const & key) const` 

Returns a header field from the request header.

e.g.: get_header_field("Host") -> "localhost".


#### Parameters
* `key` The header fields key.





#### Returns
The Header fields value or boost::none.

#### `public boost::optional< std::string > get_cookie_value(std::string const & name) const` 

Returns a cookie field from the request header.

#### Parameters
* `name` The cookie name.





#### Returns
The cookie value or boost::none.

---

# class `request_header` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string get_path() const` | 
`public std::string get_method() const` | 
`public std::string get_url() const` | 
`public std::string get_protocol() const` | 
`public std::string get_version() const` | 
`public std::string get_fragment() const` | 
`public boost::optional< std::string > get_field(std::string const & key) const` | 
`public boost::optional< std::string > get_query(std::string const & key) const` | 
`public boost::optional< std::string > get_cookie(std::string const & name) const` | 
`public  request_header() = default` | 
`public  request_header(`[`request_header_intermediate`](#structattender_1_1request__header__intermediate)` const & intermediate)` | 
`public  request_header(`[`request_header`](#classattender_1_1request__header)` const &) = default` | 
`public  request_header(`[`request_header`](#classattender_1_1request__header)` &&) = default` | 
`public `[`request_header`](#classattender_1_1request__header)` & operator=(`[`request_header`](#classattender_1_1request__header)` const &) = default` | 
`public `[`request_header`](#classattender_1_1request__header)` & operator=(`[`request_header`](#classattender_1_1request__header)` &&) = default` | 

## Members

#### `public std::string get_path() const` 





#### `public std::string get_method() const` 





#### `public std::string get_url() const` 





#### `public std::string get_protocol() const` 





#### `public std::string get_version() const` 





#### `public std::string get_fragment() const` 





#### `public boost::optional< std::string > get_field(std::string const & key) const` 





#### `public boost::optional< std::string > get_query(std::string const & key) const` 





#### `public boost::optional< std::string > get_cookie(std::string const & name) const` 





#### `public  request_header() = default` 





#### `public  request_header(`[`request_header_intermediate`](#structattender_1_1request__header__intermediate)` const & intermediate)` 





#### `public  request_header(`[`request_header`](#classattender_1_1request__header)` const &) = default` 





#### `public  request_header(`[`request_header`](#classattender_1_1request__header)` &&) = default` 





#### `public `[`request_header`](#classattender_1_1request__header)` & operator=(`[`request_header`](#classattender_1_1request__header)` const &) = default` 





#### `public `[`request_header`](#classattender_1_1request__header)` & operator=(`[`request_header`](#classattender_1_1request__header)` &&) = default` 





---

# class `request_parser` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  request_parser()` | 
`public bool feed(`[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * connection)` | 
`public `[`request_header`](#classattender_1_1request__header)` get_header() const` | 
`public bool finished() const` | 
`public std::string & get_buffer()` | Returns the header buffer.
`public std::string read_front(std::size_t length)` | Returns the first 'length' bytes from the header buffer and remote this from the buffer.
`public bool is_buffer_empty() const` | 
`public boost::optional< std::string > get_field(std::string const & key) const` | 

## Members

#### `public  request_parser()` 





#### `public bool feed(`[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * connection)` 



#### Returns
Returns true if the parser finished parsing the header.

#### `public `[`request_header`](#classattender_1_1request__header)` get_header() const` 



#### Returns
Returns the parsed header.

#### `public bool finished() const` 



#### Returns
Returns true, if the header end was consumed by the parser.

#### `public std::string & get_buffer()` 

Returns the header buffer.

The parser will consume from the front and upon finishing, this buffer will contain the rest that potentially contains the body.

#### `public std::string read_front(std::size_t length)` 

Returns the first 'length' bytes from the header buffer and remote this from the buffer.

#### Parameters
* `length` The amount of bytes to read and remove. 





#### Returns
Returns the read string. Warning: this might be smaller than 'length'.

#### `public bool is_buffer_empty() const` 



#### Returns
[get_buffer()](#classattender_1_1request__parser_1a34a9fba052431ed7ea1ebb3c009a308c).empty();

#### `public boost::optional< std::string > get_field(std::string const & key) const` 



#### Parameters
* `key` A header entry key, such as "Content-Length"





#### Returns
Returns the value associated with the key.

---

# class `request_router` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void add_route(std::string const & method,std::string const & path_template,connected_callback const & callback)` | 
`public void add_route(`[`route`](#classattender_1_1route)` const & r)` | 
`public void mount(std::string const & root_path,std::string const & path_template,mount_callback const & callback,mount_option_set const & supported_methods)` | 
`public boost::optional< `[`route`](#classattender_1_1route)` > find_route(`[`request_header`](#classattender_1_1request__header)` const & header) const` | 

## Members

#### `public void add_route(std::string const & method,std::string const & path_template,connected_callback const & callback)` 





#### `public void add_route(`[`route`](#classattender_1_1route)` const & r)` 





#### `public void mount(std::string const & root_path,std::string const & path_template,mount_callback const & callback,mount_option_set const & supported_methods)` 





#### `public boost::optional< `[`route`](#classattender_1_1route)` > find_route(`[`request_header`](#classattender_1_1request__header)` const & header) const` 





---

# class `response_handler` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  explicit response_handler(`[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * connection) noexcept` | 
`public  ~response_handler()` | 
`public `[`response_handler`](#classattender_1_1response__handler)` & append(std::string const & field,std::string const & value)` | Appends the specified value to the HTTP response header field.
`public `[`response_handler`](#classattender_1_1response__handler)` & set(std::string const & field,std::string const & value)` | Sets the response�s HTTP header field to value.
`public `[`response_handler`](#classattender_1_1response__handler)` & status(int code)` | Sets the response code.
`public `[`response_handler`](#classattender_1_1response__handler)` & type(std::string const & mime)` | Performs a mime type lookup and sets the Content-Type to the appropriate value.
`public void send(std::string const & body)` | Sends the HTTP response.
`public void send(std::vector< char > const & body)` | Sends the HTTP response.
`public void send(std::istream & body,std::function< void()> on_finish)` | Sends the HTTP response.
`public void send_file(std::string const & fileName)` | Sends the HTTP response.
`public void send_status(int code)` | This function will set the status and send the status message a string in the body.
`public `[`response_handler`](#classattender_1_1response__handler)` & location(std::string const & where)` | Sets the location http header value to the specified path value.
`public `[`response_handler`](#classattender_1_1response__handler)` & links(std::map< std::string, std::string > const & links)` | Sets the HTTP Link response header entry.
`public `[`response_handler`](#classattender_1_1response__handler)` & redirect(std::string const & where,int code)` | Performs a redirect to a different url or path.
`public void end()` | Ends the response process.
`public `[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * get_connection()` | Do NOT use this function! Returns a handle to the underlying connection.
`public void send_header(write_callback continuation)` | Do NOT use this function! Will send the header and set the "headerSent_" flag.
`public void set_cookie(`[`cookie`](#classattender_1_1cookie)` ck)` | Will set a cookie.

## Members

#### `public  explicit response_handler(`[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * connection) noexcept` 





#### `public  ~response_handler()` 





#### `public `[`response_handler`](#classattender_1_1response__handler)` & append(std::string const & field,std::string const & value)` 

Appends the specified value to the HTTP response header field.

If the header is not already set, it creates the header with the specified value.


#### Parameters
* `field` A header field identifier, such as "Warning" or "Link" 


* `value` A value that is to be appended.





#### Returns
*this for chaining.

#### `public `[`response_handler`](#classattender_1_1response__handler)` & set(std::string const & field,std::string const & value)` 

Sets the response�s HTTP header field to value.

#### Parameters
* `field` A header field identifier, such as "Warning" or "Link" 


* `value` A value that is to be appended.





#### Returns
*this for chaining.

#### `public `[`response_handler`](#classattender_1_1response__handler)` & status(int code)` 

Sets the response code.

#### Parameters
* `code` A response code 1xx, 2xx, 3xx, 4xx or 5xx





#### Returns
*this for chaining.

#### `public `[`response_handler`](#classattender_1_1response__handler)` & type(std::string const & mime)` 

Performs a mime type lookup and sets the Content-Type to the appropriate value.

If the string contains a slash, it will just take the parameter "mime" as the type. If the string starts with a dot, it will try to interpret it as a file extension. Otherwise, it will try to find it in a list. This function will throw if no mime type could be matched. Please do note, that the convenience for writing "png" instead of "image/png" results in a much higher computational cost.


#### Parameters
* `mime` A type or a file extension. Examples: .html -> text/html html -> text/html png -> image/png application/json -> application/json json -> application/json





#### Returns
*this for chaining.

#### `public void send(std::string const & body)` 

Sends the HTTP response.

After a call to send, the status and header fields can no longer be changed as they will be sent with this function. As this function completes the response, chaining will no longer be possible.

Content-Length will automatically be set, if not previously defined. Content-Type will be set to "text/plain" for this overload.


#### Parameters
* `body` A body to send.

#### `public void send(std::vector< char > const & body)` 

Sends the HTTP response.

After a call to send, the status and header fields can no longer be changed as they will be sent with this function. As this function completes the response, chaining will no longer be possible.

Content-Length will automatically be set, if not previously defined. Content-Type will be set to "application/octet-stream" for this overload.


#### Parameters
* `body` A body to send.

#### `public void send(std::istream & body,std::function< void()> on_finish)` 

Sends the HTTP response.

After a call to send, the status and header fields can no longer be changed as they will be sent with this function. As this function completes the response, chaining will no longer be possible. THE STREAM MUST BE SEEKABLE (some boost iostreams do not). THE STREAM MUST SURVIVE FOR THE ENTIRE CONNECTION.

Content-Length will automatically be set, if not previously defined.


#### Parameters
* `body` A body to send. 


* `on_finish` A callback function, that is called after the send operation finished.

#### `public void send_file(std::string const & fileName)` 

Sends the HTTP response.

After a call to send, the status and header fields can no longer be changed as they will be sent with this function. As this function completes the response, chaining will no longer be possible. The stream must provide seek and tell (some boost iostreams do not).

Content-Length will automatically be set, if not previously defined. Content-Type will be deduced from the filename if possible, "application/octet-stream" otherwise.


#### Parameters
* `fileName` A file to open in binary read mode and send.

#### `public void send_status(int code)` 

This function will set the status and send the status message a string in the body.

The code must be supported / known to attender.

Content-Length will automatically be set, if not previously defined. Content-Type will be set to "text" for this overload.


#### Parameters
* `code` A response code 1xx, 2xx, 3xx, 4xx or 5xx

#### `public `[`response_handler`](#classattender_1_1response__handler)` & location(std::string const & where)` 

Sets the location http header value to the specified path value.

#### Parameters
* `where` The location to be set in the location header.

#### `public `[`response_handler`](#classattender_1_1response__handler)` & links(std::map< std::string, std::string > const & links)` 

Sets the HTTP Link response header entry.

#### Parameters
* `links` a map that maps rel (see documentation of Link header entry) to an url.

#### `public `[`response_handler`](#classattender_1_1response__handler)` & redirect(std::string const & where,int code)` 

Performs a redirect to a different url or path.

This only sets the code and "Location" header field. This still has to be completed with an end statement (send, end)


#### Parameters
* `where` Where to redirect to. 


* `code` A response code to send. Defaults to 302.

#### `public void end()` 

Ends the response process.

Use to quickly end the response without any data. If you need to respond with data, instead use methods such as send and json. As this function completes the response, chaining will no longer be possible.

Do not call this function or any for that matter, after an exception was thrown or the request got finalized by a previous end call. The call to end invalidates all functions on [request_handler](#classattender_1_1request__handler), [response_handler](#classattender_1_1response__handler) and the [tcp_connection](#classattender_1_1tcp__connection) itself.

#### `public `[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * get_connection()` 

Do NOT use this function! Returns a handle to the underlying connection.



#### `public void send_header(write_callback continuation)` 

Do NOT use this function! Will send the header and set the "headerSent_" flag.



#### `public void set_cookie(`[`cookie`](#classattender_1_1cookie)` ck)` 

Will set a cookie.



---

# class `response_header` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  response_header()` | 
`public  response_header(`[`response_header`](#classattender_1_1response__header)` const &) = default` | 
`public  response_header(`[`response_header`](#classattender_1_1response__header)` &&) = default` | 
`public `[`response_header`](#classattender_1_1response__header)` & operator=(`[`response_header`](#classattender_1_1response__header)` const &) = default` | 
`public `[`response_header`](#classattender_1_1response__header)` & operator=(`[`response_header`](#classattender_1_1response__header)` &&) = default` | 
`public  ~response_header() = default` | 
`public void set_protocol(std::string const & protocol)` | 
`public void set_version(std::string const & version)` | 
`public void set_code(int code)` | 
`public void set_message(std::string const & message)` | 
`public void set_field(std::string const & field,std::string const & value)` | 
`public void append_field(std::string const & field,std::string const & value)` | 
`public void set_cookie(`[`cookie`](#classattender_1_1cookie)` const & cookie)` | 
`public std::string get_protocol() const` | 
`public std::string get_version() const` | 
`public int get_code() const` | 
`public std::string get_message() const` | 
`public boost::optional< std::string > get_field(std::string const & key) const` | 
`public bool has_field(std::string const & key) const` | 
`public std::string to_string() const` | 

## Members

#### `public  response_header()` 





#### `public  response_header(`[`response_header`](#classattender_1_1response__header)` const &) = default` 





#### `public  response_header(`[`response_header`](#classattender_1_1response__header)` &&) = default` 





#### `public `[`response_header`](#classattender_1_1response__header)` & operator=(`[`response_header`](#classattender_1_1response__header)` const &) = default` 





#### `public `[`response_header`](#classattender_1_1response__header)` & operator=(`[`response_header`](#classattender_1_1response__header)` &&) = default` 





#### `public  ~response_header() = default` 





#### `public void set_protocol(std::string const & protocol)` 





#### `public void set_version(std::string const & version)` 





#### `public void set_code(int code)` 





#### `public void set_message(std::string const & message)` 





#### `public void set_field(std::string const & field,std::string const & value)` 





#### `public void append_field(std::string const & field,std::string const & value)` 





#### `public void set_cookie(`[`cookie`](#classattender_1_1cookie)` const & cookie)` 





#### `public std::string get_protocol() const` 





#### `public std::string get_version() const` 





#### `public int get_code() const` 





#### `public std::string get_message() const` 





#### `public boost::optional< std::string > get_field(std::string const & key) const` 





#### `public bool has_field(std::string const & key) const` 





#### `public std::string to_string() const` 





---

# class `route` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  route(std::string method,std::string const & path_template,connected_callback const & callback)` | 
`public bool matches(`[`request_header`](#classattender_1_1request__header)` const & header) const` | 
`public std::unordered_map< std::string, std::string > get_path_parameters(std::string const & path) const` | 
`public connected_callback get_callback() const` | 

## Members

#### `public  route(std::string method,std::string const & path_template,connected_callback const & callback)` 





#### `public bool matches(`[`request_header`](#classattender_1_1request__header)` const & header) const` 





#### `public std::unordered_map< std::string, std::string > get_path_parameters(std::string const & path) const` 





#### `public connected_callback get_callback() const` 





---

# class `session` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  session(std::string id)` | 
`public std::string id() const` | 

## Members

#### `public  session(std::string id)` 





#### `public std::string id() const` 





---

# class `session_cookie_generator_interface` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`cookie`](#classattender_1_1cookie)` create_session_cookie() const` | Crates a cookie using the implemented functions of the NVI.
`public std::string create_set_cookie_string() const` | Crates a cookie using the implemented functions of the NVI and directly converts it into a string.
`public virtual  ~session_cookie_generator_interface() = default` | 

## Members

#### `public `[`cookie`](#classattender_1_1cookie)` create_session_cookie() const` 

Crates a cookie using the implemented functions of the NVI.



#### `public std::string create_set_cookie_string() const` 

Crates a cookie using the implemented functions of the NVI and directly converts it into a string.



#### `public virtual  ~session_cookie_generator_interface() = default` 





---

# class `session_data` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string serialize()` | 
`public void deserialize(std::string const & data)` | 
`public virtual  ~session_data() = default` | 

## Members

#### `public std::string serialize()` 





#### `public void deserialize(std::string const & data)` 





#### `public virtual  ~session_data() = default` 





---

# class `session_manager` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  session_manager(std::unique_ptr< `[`session_storage_interface`](#classattender_1_1session__storage__interface)` > session_storage)` | 
`public template<typename SessionT>`  <br/>`inline session_state load_session(std::string const & session_cookie_name,SessionT & session,`[`request_handler`](#classattender_1_1request__handler)` * req)` | 
`public template<typename SessionT>`  <br/>`inline SessionT make_session()` | 
`public template<typename SessionT>`  <br/>`inline void save_session(SessionT const & session)` | 
`public template<typename SessionT>`  <br/>`inline void save_session(boost::optional< SessionT > const & session)` | 
`public template<typename SessionT>`  <br/>`inline void terminate_session(SessionT const & session)` | 
`public template<typename SessionT>`  <br/>`inline void terminate_session(boost::optional< SessionT > const & session)` | 

## Members

#### `public  session_manager(std::unique_ptr< `[`session_storage_interface`](#classattender_1_1session__storage__interface)` > session_storage)` 





#### `public template<typename SessionT>`  <br/>`inline session_state load_session(std::string const & session_cookie_name,SessionT & session,`[`request_handler`](#classattender_1_1request__handler)` * req)` 





#### `public template<typename SessionT>`  <br/>`inline SessionT make_session()` 





#### `public template<typename SessionT>`  <br/>`inline void save_session(SessionT const & session)` 





#### `public template<typename SessionT>`  <br/>`inline void save_session(boost::optional< SessionT > const & session)` 





#### `public template<typename SessionT>`  <br/>`inline void terminate_session(SessionT const & session)` 





#### `public template<typename SessionT>`  <br/>`inline void terminate_session(boost::optional< SessionT > const & session)` 





---

# class `session_storage_interface` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void clear()` | Clears all sessions from the storage.
`public uint64_t size()` | Returns the amount of session in the session storage.
`public std::string create_session()` | Create a session and return the id.
`public void delete_session(std::string const & id)` | Used to kill a specific session.
`public bool get_session(std::string const & id,`[`session`](#classattender_1_1session)` & session)` | Get a session from the storage.
`public bool set_session(std::string const & id,`[`session`](#classattender_1_1session)` const & session)` | Get a session from the storage.
`public virtual  ~session_storage_interface() = default` | 

## Members

#### `public void clear()` 

Clears all sessions from the storage.



#### `public uint64_t size()` 

Returns the amount of session in the session storage.

> Imlementation might be slow! Do not abuse.

#### `public std::string create_session()` 

Create a session and return the id.

DO NOT USE AUTOINCREMENT IDs.

#### `public void delete_session(std::string const & id)` 

Used to kill a specific session.



#### `public bool get_session(std::string const & id,`[`session`](#classattender_1_1session)` & session)` 

Get a session from the storage.

#### Parameters
* `id` The session id. 


* `data` [out] Some sort of session. 





#### Returns
Returns whether the session exists or not.

#### `public bool set_session(std::string const & id,`[`session`](#classattender_1_1session)` const & session)` 

Get a session from the storage.

#### Parameters
* `id` The session id. 


* `data` Some sort of session. 





#### Returns
Returns whether the session exists or not.

#### `public virtual  ~session_storage_interface() = default` 





---

# class `ssl_context_interface` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public boost::asio::ssl::context * get_ssl_context()` | 
`public inline virtual  ~ssl_context_interface()` | 

## Members

#### `public boost::asio::ssl::context * get_ssl_context()` 





#### `public inline virtual  ~ssl_context_interface()` 





---

# class `ssl_example_context` 

```
class ssl_example_context
  : public attender::ssl_context_interface
```  

This is an example implementation for an ssl context, that uses server certificates, but no client certificates.

A passphrase can be provided. You should probably use your own implementation for the [ssl_context_interface](#classattender_1_1ssl__context__interface), as I cannot guarantee having no security flaws in this implementation. Therefore I chose to call this "ssl_example_context", even though it is a typical implementation for regular HTTPS applications.

It only supports PEM format keys, not ASN1, even though boost does.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  ssl_example_context(std::string const & private_key_file,std::string const & certificate_file,std::string passphrase)` | 
`public  ssl_example_context(std::string const & private_key_file,std::string const & certificate_file,password_callback_type passphrase_provider)` | 
`public  ssl_example_context(std::string const & private_key_file,std::string const & certificate_file)` | 
`public  ~ssl_example_context() = default` | 
`public virtual boost::asio::ssl::context * get_ssl_context()` | 

## Members

#### `public  ssl_example_context(std::string const & private_key_file,std::string const & certificate_file,std::string passphrase)` 





#### `public  ssl_example_context(std::string const & private_key_file,std::string const & certificate_file,password_callback_type passphrase_provider)` 





#### `public  ssl_example_context(std::string const & private_key_file,std::string const & certificate_file)` 





#### `public  ~ssl_example_context() = default` 





#### `public virtual boost::asio::ssl::context * get_ssl_context()` 





---

# class `tcp_basic_server` 

```
class tcp_basic_server
  : public attender::tcp_server_interface
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  tcp_basic_server(asio::io_service * service,error_callback on_error,`[`settings`](#structattender_1_1settings)` setting)` | Creates a [tcp_basic_server](#classattender_1_1tcp__basic__server).
`public  ~tcp_basic_server()` | Destructor.
`public virtual void start(std::string const & port,std::string const & host)` | Starts the server on the port (0-65536 or "http", abides boost asio behaviour) on the interface "host".
`public virtual void stop()` | Stops the server and terminates all connections.
`public virtual `[`settings`](#structattender_1_1settings)` get_settings() const` | Returns a copy of the server settings.
`public void get(std::string const & path_template,connected_callback const & on_connect)` | Will add a routing for get requests.
`public void put(std::string const & path_template,connected_callback const & on_connect)` | Will add a routing for put requests.
`public void post(std::string const & path_template,connected_callback const & on_connect)` | Will add a routing for post requests.
`public void head(std::string const & path_template,connected_callback const & on_connect)` | Will add a routing for head requests.
`public void delete_(std::string const & path_template,connected_callback const & on_connect)` | Will add a routing for delete_ requests.
`public void options(std::string const & path_template,connected_callback const & on_connect)` | Will add a routing for options requests.
`public void connect(std::string const & path_template,connected_callback const & on_connect)` | Will add a routing for connect requests.
`public void route(std::string const & route_name,std::string const & path_template,connected_callback const & on_connect)` | Will add a routing for a custom requests method string (they cannot contain spaces).
`public virtual `[`connection_manager`](#classattender_1_1connection__manager)` * get_connections()` | Returns a pointer to the connection manager.
`public void mount(std::string const & root_path,std::string const & path_template,mount_callback const & on_connect,mount_option_set const & supported_methods)` | mounts a path on the local system, so it can be accessed by http requests.
`protected asio::io_service * service_` | 
`protected boost::asio::ip::tcp::acceptor acceptor_` | 
`protected boost::asio::ip::tcp::endpoint local_endpoint_` | 
`protected `[`connection_manager`](#classattender_1_1connection__manager)` connections_` | 
`protected `[`request_router`](#classattender_1_1request__router)` router_` | 
`protected `[`settings`](#structattender_1_1settings)` settings_` | 
`protected error_callback on_error_` | 
`protected missing_handler_callback on_missing_handler_` | 
`protected void do_accept()` | 

## Members

#### `public  tcp_basic_server(asio::io_service * service,error_callback on_error,`[`settings`](#structattender_1_1settings)` setting)` 

Creates a [tcp_basic_server](#classattender_1_1tcp__basic__server).

#### Parameters
* `the` boost::asio::io_service. Every server needs to know it's io_service (see boost asio documentation) 


* `error_callback` The error callback is called whenever an exception is thrown somewhere inside the server or connection internals. The affected connection will be closed, or the server stopped, if thrown outside of a connection context. 


* `settings` The settings of the server. 





**See also**: [attender::settings](#structattender_1_1settings)

#### `public  ~tcp_basic_server()` 

Destructor.



#### `public virtual void start(std::string const & port,std::string const & host)` 

Starts the server on the port (0-65536 or "http", abides boost asio behaviour) on the interface "host".

#### Parameters
* `port` The port to bind to. 


* `host` The target interface. "0.0.0.0" is the default value meaning, that it shall bind on any interface.

#### `public virtual void stop()` 

Stops the server and terminates all connections.

What happens to connections amidst transactions is undefined. Operations will be aborted and streams closed.

#### `public virtual `[`settings`](#structattender_1_1settings)` get_settings() const` 

Returns a copy of the server settings.



#### `public void get(std::string const & path_template,connected_callback const & on_connect)` 

Will add a routing for get requests.

#### Parameters
* `path_template` A template for paths. These templates will be parsed and if a match occurs in a request, the routing will be used. 


* `connect_callback` A callback which gets called upon a request is received, that matches the path_template.

#### `public void put(std::string const & path_template,connected_callback const & on_connect)` 

Will add a routing for put requests.

#### Parameters
* `path_template` A template for paths. These templates will be parsed and if a match occurs in a request, the routing will be used. 


* `connect_callback` A callback which gets called upon a request is received, that matches the path_template.

#### `public void post(std::string const & path_template,connected_callback const & on_connect)` 

Will add a routing for post requests.

#### Parameters
* `path_template` A template for paths. These templates will be parsed and if a match occurs in a request, the routing will be used. 


* `connect_callback` A callback which gets called upon a request is received, that matches the path_template.

#### `public void head(std::string const & path_template,connected_callback const & on_connect)` 

Will add a routing for head requests.

#### Parameters
* `path_template` A template for paths. These templates will be parsed and if a match occurs in a request, the routing will be used. 


* `connect_callback` A callback which gets called upon a request is received, that matches the path_template.

#### `public void delete_(std::string const & path_template,connected_callback const & on_connect)` 

Will add a routing for delete_ requests.

#### Parameters
* `path_template` A template for paths. These templates will be parsed and if a match occurs in a request, the routing will be used. 


* `connect_callback` A callback which gets called upon a request is received, that matches the path_template.

#### `public void options(std::string const & path_template,connected_callback const & on_connect)` 

Will add a routing for options requests.

#### Parameters
* `path_template` A template for paths. These templates will be parsed and if a match occurs in a request, the routing will be used. 


* `connect_callback` A callback which gets called upon a request is received, that matches the path_template.

#### `public void connect(std::string const & path_template,connected_callback const & on_connect)` 

Will add a routing for connect requests.

#### Parameters
* `path_template` A template for paths. These templates will be parsed and if a match occurs in a request, the routing will be used. 


* `connect_callback` A callback which gets called upon a request is received, that matches the path_template.

#### `public void route(std::string const & route_name,std::string const & path_template,connected_callback const & on_connect)` 

Will add a routing for a custom requests method string (they cannot contain spaces).

#### Parameters
* `path_template` A template for paths. These templates will be parsed and if a match occurs in a request, the routing will be used. 


* `connect_callback` A callback which gets called upon a request is received, that matches the path_template.

#### `public virtual `[`connection_manager`](#classattender_1_1connection__manager)` * get_connections()` 

Returns a pointer to the connection manager.

It holds all active connections.


#### Returns
Returns a pointer to the [connection_manager](#classattender_1_1connection__manager).

#### `public void mount(std::string const & root_path,std::string const & path_template,mount_callback const & on_connect,mount_option_set const & supported_methods)` 

mounts a path on the local system, so it can be accessed by http requests.

Any requests on that path will result in corresponding actions that can be enabled or disabled.

BY DEFAULT, ONLY GET, HEAD AND OPTIONS ARE ENABLED. A get request will load and transfer the file if it exists, 404 is returned otherwise. A put/post will create a file and fill it with the sent data. A delete request will delete the file specified A head request will only read file properties, but not transfer the file. An options request will reply with "get, put, post, delete, head" A connect request, or any other custom request, will not be routed.

The on_connect handler will be called prior to the execution, so the option exists to deny or abort request. After the handler finished, the return value will be checked. A return value of false will mean, that the connection is to be aborted. Do not close the connection on your or do a send operation on it.

All requests will be jailed to the path, but include subdirectories, except if disabled.


#### Parameters
* `root_path` The path to jail to. 


* `path_template` Presume root_path is /home/user/bla and path_template is /home, then requests to /home will be redirected to /home/user/bla 


* `on_connect` A handler called before executing operations. The handler may return false, if e.g. dubious / unauthorized.

#### `protected asio::io_service * service_` 





#### `protected boost::asio::ip::tcp::acceptor acceptor_` 





#### `protected boost::asio::ip::tcp::endpoint local_endpoint_` 





#### `protected `[`connection_manager`](#classattender_1_1connection__manager)` connections_` 





#### `protected `[`request_router`](#classattender_1_1request__router)` router_` 





#### `protected `[`settings`](#structattender_1_1settings)` settings_` 





#### `protected error_callback on_error_` 





#### `protected missing_handler_callback on_missing_handler_` 





#### `protected void do_accept()` 





---

# class `tcp_connection` 

```
class tcp_connection
  : public attender::tcp_connection_base< asio::ip::tcp::socket >
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  explicit tcp_connection(`[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * parent,boost::asio::ip::tcp::socket && socket)` | 
`public  ~tcp_connection() = default` | 
`public virtual void shutdown()` | 

## Members

#### `public  explicit tcp_connection(`[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * parent,boost::asio::ip::tcp::socket && socket)` 





#### `public  ~tcp_connection() = default` 





#### `public virtual void shutdown()` 





---

# class `tcp_connection_base` 

```
class tcp_connection_base
  : public attender::tcp_connection_interface
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  explicit tcp_connection_base(`[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * parent,SocketT * socket)` | 
`public inline  explicit tcp_connection_base(`[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * parent,SocketT && socket,SocketT &&)` | 
`public inline  ~tcp_connection_base()` | 
`public inline virtual void start()` | Starts asynchronous reading.
`public inline virtual void stop()` | Closes the socket and aborts all messaging Also removes the livetime bindings.
`public template<typename IteratorT>`  <br/>`inline void write(IteratorT && begin,IteratorT && end,write_callback handler)` | Gracefully shuts the socket down.
`public inline virtual void write(std::vector< char > const & container,write_callback handler)` | This function writes the whole container onto the stream.
`public inline virtual void write(std::istream & stream,write_callback handler)` | This function writes the istream onto the tcp stream.
`public inline virtual void write(std::string const & string,write_callback handler)` | This function writes the string onto the tcp stream.
`public inline virtual void set_read_callback(read_callback const & new_read_callback)` | Sets the read callback, which is called when a read operation finishes.
`public inline virtual void read()` | Read more bytes into the buffer.
`public inline virtual std::size_t ready_count() const` | Returns the amount of bytes that remain in the read buffer.
`public inline virtual buffer_iterator begin() const` | Returns the beginning of the read buffer.
`public inline virtual buffer_iterator end() const` | Returns the end of the read buffer.
`public inline virtual std::vector< char > & get_read_buffer()` | Returns the read buffer.
`public inline virtual `[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * get_parent()` | Returns the tcp server behind this tcp connection.
`public inline virtual boost::asio::ip::tcp::socket::lowest_layer_type * get_socket()` | Return the associated socket.
`public inline virtual std::string get_remote_address() const` | Returns the remote host address.
`public inline virtual unsigned short get_remote_port() const` | Returns the remote host port.
`protected `[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * parent_` | 
`protected std::unique_ptr< SocketT > socket_` | 
`protected std::vector< char > buffer_` | 
`protected std::vector< char > write_buffer_` | 
`protected read_callback read_callback_inst_` | 
`protected std::size_t bytes_ready_` | 
`protected boost::asio::deadline_timer read_timeout_timer_` | 
`protected std::atomic_bool closed_` | 
`protected std::unique_ptr< `[`lifetime_binding`](#classattender_1_1lifetime__binding)` > kept_alive_` | 

## Members

#### `public inline  explicit tcp_connection_base(`[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * parent,SocketT * socket)` 





#### `public inline  explicit tcp_connection_base(`[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * parent,SocketT && socket,SocketT &&)` 





#### `public inline  ~tcp_connection_base()` 





#### `public inline virtual void start()` 

Starts asynchronous reading.



#### `public inline virtual void stop()` 

Closes the socket and aborts all messaging Also removes the livetime bindings.



#### `public template<typename IteratorT>`  <br/>`inline void write(IteratorT && begin,IteratorT && end,write_callback handler)` 

Gracefully shuts the socket down.

This function writes all the bytes from begin to end onto the stream. The handler function is called when the write operation completes. Do not (!) call write while another write operation is in progress!

#### `public inline virtual void write(std::vector< char > const & container,write_callback handler)` 

This function writes the whole container onto the stream.

The handler function is called when the write operation completes. Do not (!) call write while another write operation is in progress!

#### `public inline virtual void write(std::istream & stream,write_callback handler)` 

This function writes the istream onto the tcp stream.

The handler function is called when the write operation completes. Do not (!) call write while another write operation is in progress!

#### `public inline virtual void write(std::string const & string,write_callback handler)` 

This function writes the string onto the tcp stream.

The handler function is called when the write operation completes. Do not (!) call write while another write operation is in progress!

#### `public inline virtual void set_read_callback(read_callback const & new_read_callback)` 

Sets the read callback, which is called when a read operation finishes.



#### `public inline virtual void read()` 

Read more bytes into the buffer.

This will overwrite the buffer.

#### `public inline virtual std::size_t ready_count() const` 

Returns the amount of bytes that remain in the read buffer.

#### Returns
A number of bytes that can be taken from the buffer.

#### `public inline virtual buffer_iterator begin() const` 

Returns the beginning of the read buffer.

#### Returns
An iterator to the read buffer.

#### `public inline virtual buffer_iterator end() const` 

Returns the end of the read buffer.

#### Returns
An iterator to the read buffer.

#### `public inline virtual std::vector< char > & get_read_buffer()` 

Returns the read buffer.

Used in [request_handler](#classattender_1_1request__handler) class.

#### `public inline virtual `[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * get_parent()` 

Returns the tcp server behind this tcp connection.

Do not abuse.

#### `public inline virtual boost::asio::ip::tcp::socket::lowest_layer_type * get_socket()` 

Return the associated socket.



#### `public inline virtual std::string get_remote_address() const` 

Returns the remote host address.

#### Returns
empty string on fail, or address on success.

#### `public inline virtual unsigned short get_remote_port() const` 

Returns the remote host port.

#### Returns
0 on failure, or any other number that is the port (on success).

#### `protected `[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * parent_` 





#### `protected std::unique_ptr< SocketT > socket_` 





#### `protected std::vector< char > buffer_` 





#### `protected std::vector< char > write_buffer_` 





#### `protected read_callback read_callback_inst_` 





#### `protected std::size_t bytes_ready_` 





#### `protected boost::asio::deadline_timer read_timeout_timer_` 





#### `protected std::atomic_bool closed_` 





#### `protected std::unique_ptr< `[`lifetime_binding`](#classattender_1_1lifetime__binding)` > kept_alive_` 





---

# class `tcp_connection_interface` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void start()` | 
`public void stop()` | 
`public void shutdown()` | 
`public void read()` | 
`public void write(std::istream & stream,write_callback handler)` | 
`public void write(std::string const & string,write_callback handler)` | 
`public void write(std::vector< char > const & container,write_callback handler)` | 
`public std::size_t ready_count() const` | 
`public buffer_iterator begin() const` | 
`public buffer_iterator end() const` | 
`public std::vector< char > & get_read_buffer()` | 
`public std::string get_remote_address() const` | 
`public unsigned short get_remote_port() const` | 
`public `[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * get_parent()` | 
`public void set_read_callback(read_callback const & new_read_callback)` | 
`public boost::asio::ip::tcp::socket::lowest_layer_type * get_socket()` | 
`public virtual  ~tcp_connection_interface() = default` | 
`public `[`response_handler`](#classattender_1_1response__handler)` & get_response_handler()` | 
`public `[`request_handler`](#classattender_1_1request__handler)` & get_request_handler()` | 

## Members

#### `public void start()` 





#### `public void stop()` 





#### `public void shutdown()` 





#### `public void read()` 





#### `public void write(std::istream & stream,write_callback handler)` 





#### `public void write(std::string const & string,write_callback handler)` 





#### `public void write(std::vector< char > const & container,write_callback handler)` 





#### `public std::size_t ready_count() const` 





#### `public buffer_iterator begin() const` 





#### `public buffer_iterator end() const` 





#### `public std::vector< char > & get_read_buffer()` 





#### `public std::string get_remote_address() const` 





#### `public unsigned short get_remote_port() const` 





#### `public `[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * get_parent()` 





#### `public void set_read_callback(read_callback const & new_read_callback)` 





#### `public boost::asio::ip::tcp::socket::lowest_layer_type * get_socket()` 





#### `public virtual  ~tcp_connection_interface() = default` 





#### `public `[`response_handler`](#classattender_1_1response__handler)` & get_response_handler()` 





#### `public `[`request_handler`](#classattender_1_1request__handler)` & get_request_handler()` 





---

# class `tcp_read_sink` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  tcp_read_sink()` | 
`public virtual  ~tcp_read_sink() = default` | 
`public uint64_t write(const char * data,uint64_t size)` | 
`public uint64_t write(std::vector< char > const & buffer,uint64_t amount)` | 
`public uint64_t get_total_bytes_written() const` | 
`protected uint64_t written_bytes_` | 

## Members

#### `public  tcp_read_sink()` 



#### Parameters
* `max_bytes` The parameter configures the maximum amount of bytes that this sink accepts. If this number is exceeded,

#### `public virtual  ~tcp_read_sink() = default` 





#### `public uint64_t write(const char * data,uint64_t size)` 



#### Parameters
* `data` The data to write to the sink 


* `size` The amount of bytes to write to the sink.





#### Returns
Returns the actual amount of bytes written to the sink.

#### `public uint64_t write(std::vector< char > const & buffer,uint64_t amount)` 



#### Parameters
* `buffer` The data to write to the sink. 


* `amount` The amount of bytes to write to the sink.





#### Returns
Returns the actual amount of bytes written to the sink.

#### `public uint64_t get_total_bytes_written() const` 



#### Returns
Returns the total amount of bytes that were written using this particular sink instance.

#### `protected uint64_t written_bytes_` 





---

# class `tcp_secure_connection` 

```
class tcp_secure_connection
  : public attender::tcp_connection_base< boost::asio::ssl::stream< boost::asio::ip::tcp::socket > >
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  explicit tcp_secure_connection(`[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * parent,ssl_socket_type * socket)` | 
`public inline  ~tcp_secure_connection()` | 
`public virtual void shutdown()` | 
`public ssl_socket_type * get_secure_socket()` | 

## Members

#### `public  explicit tcp_secure_connection(`[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * parent,ssl_socket_type * socket)` 





#### `public inline  ~tcp_secure_connection()` 





#### `public virtual void shutdown()` 





#### `public ssl_socket_type * get_secure_socket()` 





---

# class `tcp_secure_server` 

```
class tcp_secure_server
  : public attender::tcp_basic_server
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  tcp_secure_server(asio::io_service * service,std::unique_ptr< `[`ssl_context_interface`](#classattender_1_1ssl__context__interface)` > context,error_callback on_error,`[`settings`](#structattender_1_1settings)` setting)` | 
`public  ~tcp_secure_server() = default` | 
`protected virtual void do_accept()` | 

## Members

#### `public  tcp_secure_server(asio::io_service * service,std::unique_ptr< `[`ssl_context_interface`](#classattender_1_1ssl__context__interface)` > context,error_callback on_error,`[`settings`](#structattender_1_1settings)` setting)` 





#### `public  ~tcp_secure_server() = default` 





#### `protected virtual void do_accept()` 





---

# class `tcp_server` 

```
class tcp_server
  : public attender::tcp_basic_server
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  tcp_server(asio::io_service * service,error_callback on_error,`[`settings`](#structattender_1_1settings)` setting)` | 
`public  ~tcp_server() = default` | 
`protected virtual void do_accept()` | 

## Members

#### `public  tcp_server(asio::io_service * service,error_callback on_error,`[`settings`](#structattender_1_1settings)` setting)` 





#### `public  ~tcp_server() = default` 





#### `protected virtual void do_accept()` 





---

# class `tcp_server_interface` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual  ~tcp_server_interface() = default` | 
`public void start(std::string const & port,std::string const & host)` | 
`public void stop()` | 
`public `[`settings`](#structattender_1_1settings)` get_settings() const` | 
`public `[`connection_manager`](#classattender_1_1connection__manager)` * get_connections()` | 

## Members

#### `public virtual  ~tcp_server_interface() = default` 





#### `public void start(std::string const & port,std::string const & host)` 





#### `public void stop()` 





#### `public `[`settings`](#structattender_1_1settings)` get_settings() const` 





#### `public `[`connection_manager`](#classattender_1_1connection__manager)` * get_connections()` 





---

# class `tcp_stream_device` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  tcp_stream_device(`[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * connection)` | 
`public inline std::streamsize read(char_type * s,std::streamsize n)` | 

## Members

#### `public inline  tcp_stream_device(`[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * connection)` 





#### `public inline std::streamsize read(char_type * s,std::streamsize n)` 





---

# class `tcp_stream_sink` 

```
class tcp_stream_sink
  : public attender::tcp_read_sink
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  explicit tcp_stream_sink(std::ostream * sink)` | 
`public virtual uint64_t write(const char * data,uint64_t size)` | 
`public virtual uint64_t write(std::vector< char > const & buffer,uint64_t amount)` | 

## Members

#### `public  explicit tcp_stream_sink(std::ostream * sink)` 





#### `public virtual uint64_t write(const char * data,uint64_t size)` 



#### Parameters
* `data` The data to write to the sink 


* `size` The amount of bytes to write to the sink.





#### Returns
Returns the actual amount of bytes written to the sink.

#### `public virtual uint64_t write(std::vector< char > const & buffer,uint64_t amount)` 



#### Parameters
* `buffer` The data to write to the sink. 


* `amount` The amount of bytes to write to the sink.





#### Returns
Returns the actual amount of bytes written to the sink.

---

# class `tcp_string_sink` 

```
class tcp_string_sink
  : public attender::tcp_read_sink
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  explicit tcp_string_sink(std::string * sink)` | 
`public uint64_t write(const char * data,std::size_t size)` | 
`public uint64_t write(std::vector< char > const & buffer,std::size_t amount)` | 

## Members

#### `public  explicit tcp_string_sink(std::string * sink)` 





#### `public uint64_t write(const char * data,std::size_t size)` 





#### `public uint64_t write(std::vector< char > const & buffer,std::size_t amount)` 





---

# class `thread_pooler` 

```
class thread_pooler
  : public attender::async_model
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  thread_pooler(asio::io_service * context,std::size_t thread_count)` | 
`public  ~thread_pooler()` | 
`protected virtual void setup_impl()` | Setups the [async_model](#classattender_1_1async__model).
`protected virtual void teardown_impl()` | Tears down the internals.

## Members

#### `public  thread_pooler(asio::io_service * context,std::size_t thread_count)` 





#### `public  ~thread_pooler()` 





#### `protected virtual void setup_impl()` 

Setups the [async_model](#classattender_1_1async__model).

Must be overridden by the deriving class. The subclass can decide to call this by default on construction. There may be instances however, where setup on construction is undesirable, or impossible.

#### `protected virtual void teardown_impl()` 

Tears down the internals.



---

# class `uuid_session_cookie_generator` 

```
class uuid_session_cookie_generator
  : public attender::session_cookie_generator_interface
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  uuid_session_cookie_generator(bool secure,bool http_only,uint64_t max_age,std::string domain)` | UUID session generator using the given options.
`public  uuid_session_cookie_generator(bool secure,uint64_t max_age,bool http_only,std::string domain)` | UUID session generator using the given options.

## Members

#### `public  uuid_session_cookie_generator(bool secure,bool http_only,uint64_t max_age,std::string domain)` 

UUID session generator using the given options.

#### Parameters
* `secure` Secure cookies can only be used over SSL. Note: Never use identifying cookies without SSL. 


* `http_only` Cookie only available to http client, not to scripts, such as JavaScript. 


* `max_age` The maximum age of the session cookie. 


* `domain` the domain this cookie is valid for.

#### `public  uuid_session_cookie_generator(bool secure,uint64_t max_age,bool http_only,std::string domain)` 

UUID session generator using the given options.

#### Parameters
* `secure` Secure cookies can only be used over SSL. Note: Never use identifying cookies without SSL. 


* `http_only` Cookie only available to http client, not to scripts, such as JavaScript. 


* `max_age` The maximum age of the session cookie. 


* `domain` the domain this cookie is valid for.

---

# struct `header_limitations_error` 

```
struct header_limitations_error
  : public runtime_error
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public template<typename T>`  <br/>`inline  header_limitations_error(T && msg)` | 

## Members

#### `public template<typename T>`  <br/>`inline  header_limitations_error(T && msg)` 





---

# struct `request_header_intermediate` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string method` | 
`public std::string url` | 
`public std::string protocol` | 
`public std::string version` | 
`public std::unordered_map< std::string, std::string > fields` | 
`public std::unordered_map< std::string, std::string > cookies` | 

## Members

#### `public std::string method` 





#### `public std::string url` 





#### `public std::string protocol` 





#### `public std::string version` 





#### `public std::unordered_map< std::string, std::string > fields` 





#### `public std::unordered_map< std::string, std::string > cookies` 





---

# struct `settings` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public bool trust_proxy` | 

## Members

#### `public bool trust_proxy` 





---

# struct `stream_keeper` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::istream * stream` | 
`public inline  stream_keeper(std::istream & stream)` | 
`public inline  operator std::istream &()` | 

## Members

#### `public std::istream * stream` 





#### `public inline  stream_keeper(std::istream & stream)` 





#### `public inline  operator std::istream &()` 





---

# struct `uuid_generator` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

