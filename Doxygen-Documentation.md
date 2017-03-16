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
# class `async_model` {#classattender_1_1async__model}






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

### `public virtual  ~async_model() = default` {#classattender_1_1async__model_1a651cc6c49aae84a9d8e85485a57089b9}

Every model has to be tore down on destruction.



### `public  async_model() = default` {#classattender_1_1async__model_1ac384bc669fcaa45ec10636d11899aea4}





### `public  async_model(`[`async_model`](#classattender_1_1async__model)` const &) = delete` {#classattender_1_1async__model_1abe41e30828a95e5f797571dd02c97715}





### `public `[`async_model`](#classattender_1_1async__model)` & operator=(`[`async_model`](#classattender_1_1async__model)` const &) = delete` {#classattender_1_1async__model_1ab7591dc292fb195166957a3acf21b4f5}





### `public void setup()` {#classattender_1_1async__model_1a9d72747edbc686708caa05c5d795860a}





### `public void teardown()` {#classattender_1_1async__model_1ac523b7c7a71a58023f5a566813726ab9}





### `protected void setup_impl()` {#classattender_1_1async__model_1ae2207846ed9a2c55efa9067f790b80b5}

Setups the [async_model](#classattender_1_1async__model).

Must be overridden by the deriving class. The subclass can decide to call this by default on construction. There may be instances however, where setup on construction is undesirable, or impossible.

### `protected void teardown_impl()` {#classattender_1_1async__model_1a55ad7a8f0a59a0fb07bfc8aa89c22c9e}

Tears down the internals.



# class `callback_wrapper` {#classattender_1_1callback__wrapper}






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

### `public inline  callback_wrapper()` {#classattender_1_1callback__wrapper_1aadfbcb18ab5afd5b5f28a79b837fb0d2}





### `public template<typename FunctionT>`  <br/>`inline `[`callback_wrapper`](#classattender_1_1callback__wrapper)` & then(FunctionT const & f)` {#classattender_1_1callback__wrapper_1a84049b945c6dd54b8edde342e746b360}

Sets a continuation function.



### `public template<typename FunctionT>`  <br/>`inline `[`callback_wrapper`](#classattender_1_1callback__wrapper)` & then(FunctionT && f)` {#classattender_1_1callback__wrapper_1ae33e0a1c435138e0ad06e7d808de7ca0}

Sets a continuation function.



### `public template<typename FunctionT>`  <br/>`inline `[`callback_wrapper`](#classattender_1_1callback__wrapper)` & except(FunctionT const & f)` {#classattender_1_1callback__wrapper_1a49a562dab0e2d80048f9559e2c16215a}

Sets an error callback.



### `public template<typename FunctionT>`  <br/>`inline `[`callback_wrapper`](#classattender_1_1callback__wrapper)` & except(FunctionT && f)` {#classattender_1_1callback__wrapper_1a5c5b8772d474fd1dc0f0eff72d363b64}

Sets an error callback.



### `public inline void fullfill()` {#classattender_1_1callback__wrapper_1a4c19f9d4b60247a3aa09b8977895cf98}

Fullfill the "promise-like" callback wrapper.

Will either call func_ or set a flag, that then calls the function immediately.

### `public inline void error(boost::system::error_code const & ec)` {#classattender_1_1callback__wrapper_1a3bd583c13792c1f6873a1968ffaf0eda}

Same as fullfill, but instead of calling the continuation function, it will call the error handler function with the ec.



# class `connection_manager` {#classattender_1_1connection__manager}






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  ~connection_manager()` | 
`public template<typename T,typename SocketT>`  <br/>`inline `[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * create(`[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * server,SocketT * socket)` | 
`public template<typename T,typename SocketT>`  <br/>`inline `[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * create(`[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * server,SocketT && socket)` | 
`public void clear()` | 
`public void remove(`[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * connection)` | 

## Members

### `public  ~connection_manager()` {#classattender_1_1connection__manager_1aeb324d68342fb55f9d9d162bf174ae94}





### `public template<typename T,typename SocketT>`  <br/>`inline `[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * create(`[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * server,SocketT * socket)` {#classattender_1_1connection__manager_1a1c4f512467fe7e3d888bc2bda09d29d8}





### `public template<typename T,typename SocketT>`  <br/>`inline `[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * create(`[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * server,SocketT && socket)` {#classattender_1_1connection__manager_1a8c5319560060f789aaa0d1c2175aea5c}





### `public void clear()` {#classattender_1_1connection__manager_1a2f3809c4afbc2a744e7cbb44faca5b15}





### `public void remove(`[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * connection)` {#classattender_1_1connection__manager_1a7dc36478bf555cbe9ea55a419c62e88d}





# class `cookie` {#classattender_1_1cookie}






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

### `public  explicit cookie()` {#classattender_1_1cookie_1a4cc1abd2b6c7ffb3604fcb2ccc3cf9f5}

Creates a fresh session cookie.



### `public  explicit cookie(std::string const & name,std::string const & value)` {#classattender_1_1cookie_1a04801fba5ec65534212957a6d0ae9986}

Create a cookie, setting only name and value.



### `public `[`cookie`](#classattender_1_1cookie)` & set_name(std::string const & name)` {#classattender_1_1cookie_1a3134c5ffd686f500a57c330d579cc760}

Set cookie name.



### `public `[`cookie`](#classattender_1_1cookie)` & set_value(std::string const & value)` {#classattender_1_1cookie_1a242e9940d3dff309e9130fe1e366d01f}

Set cookie value.



### `public `[`cookie`](#classattender_1_1cookie)` & set_expiry(`[`date`](#classattender_1_1date)` const & expires)` {#classattender_1_1cookie_1a53fcabdec521f6e2a5c5237e9bd77b15}

Set cookie expiration date.



### `public `[`cookie`](#classattender_1_1cookie)` & make_session_cookie()` {#classattender_1_1cookie_1a02e5e315bf4e855c5bc62ac04273ccd9}

Removes the expiration date.

All cookies are session cookies after creation, so no need to call this for fresh cookies.

### `public `[`cookie`](#classattender_1_1cookie)` & set_secure(bool secure)` {#classattender_1_1cookie_1adb4839f390469932afdcfa38f3e3e090}

Set whether or not the cookie shall be a secure cookie.

#### Parameters
* `secure` The cookie will only be used over HTTPS if true.

### `public `[`cookie`](#classattender_1_1cookie)` & set_http_only(bool http_only)` {#classattender_1_1cookie_1a69d5fe85704947110f9f86ca81f579e2}

Set whether or not, the cookie shall be accessible by scripting languages.

This feature implemented by some browsers reduces XSS vulnerability.


#### Parameters
* `http_only` The cookie will not be accessible by JavaScript etc when true.

### `public `[`cookie`](#classattender_1_1cookie)` & set_domain(std::string const & domain)` {#classattender_1_1cookie_1aa6ce527b3205ad7414f5ca4d2f840731}

Set the Domain attribute of the cookie.



### `public `[`cookie`](#classattender_1_1cookie)` & set_path(std::string const & path)` {#classattender_1_1cookie_1ac0708b640314869e71bb1234ed07c115}

Set the path on which the cookie shall be accessible from.



### `public `[`cookie`](#classattender_1_1cookie)` & set_max_age(uint64_t age)` {#classattender_1_1cookie_1a5686f4a17065b30503daccbc965947c4}

Set the path on which the cookie shall be accessible from.



### `public std::string get_name() const` {#classattender_1_1cookie_1a9c7b056bc673fe99cc6921783949a6fd}

Returns the cookie name.



### `public std::string get_value() const` {#classattender_1_1cookie_1ad7ad9813a6bbf913c1473f96fc96546d}

Returns the cookie value.



### `public bool is_secure() const` {#classattender_1_1cookie_1a3ccba2f9540d58d72a677004591e66ff}

Returns whether the cookie is secure or not.



### `public bool is_http_only() const` {#classattender_1_1cookie_1a4478aa8d8397c303f81a307fa1793c9d}

Returns whether the cookie is "HttpOnly" or not.



### `public std::string get_path() const` {#classattender_1_1cookie_1a25f3cc1753de596bb940182c8d487613}

Returns the path attribution.



### `public std::string get_domain() const` {#classattender_1_1cookie_1a52379fa8828426612a9fbdaaec6d406a}

Returns the domain attribution.



### `public uint64_t get_max_age() const` {#classattender_1_1cookie_1aaf165a4e73cc2d5b8377264b4240c50f}

Get the maximum age of the cookie.



### `public std::string to_set_cookie_string() const` {#classattender_1_1cookie_1ae3ac8ed87c8dab84c0865e4b159718ae}

Creates a set cookie string.



# class `date` {#classattender_1_1date}






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  date(std::chrono::system_clock::time_point time_point)` | Creates a time date object from a specific time point.
`public  date()` | Creates a time date object from "system_clock::now".
`public std::chrono::system_clock::time_point & get_time_point()` | Returns a reference to the contained time point.
`public std::string to_gmt_string() const` | Converts the contained time point to a time format representation specified in RFC 2616 Section 3.3.1.

## Members

### `public  date(std::chrono::system_clock::time_point time_point)` {#classattender_1_1date_1a771ff5dc0e04e7b6f6d09e004efbcf85}

Creates a time date object from a specific time point.



### `public  date()` {#classattender_1_1date_1acf9bc7cd17c9cce915cd0798030ab717}

Creates a time date object from "system_clock::now".



### `public std::chrono::system_clock::time_point & get_time_point()` {#classattender_1_1date_1ab895928cfb3d767e9120156ad154e1af}

Returns a reference to the contained time point.

Meant to be modified using STL means and ways. No need to reimplement the stuff here.

### `public std::string to_gmt_string() const` {#classattender_1_1date_1ab823ae0a86c7210032daa59e8aac9332}

Converts the contained time point to a time format representation specified in RFC 2616 Section 3.3.1.



# class `lifetime_binding` {#classattender_1_1lifetime__binding}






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

### `public  lifetime_binding(`[`request_handler`](#classattender_1_1request__handler)` * req,`[`response_handler`](#classattender_1_1response__handler)` * res)` {#classattender_1_1lifetime__binding_1a452dfb9019c40b3c398e50dc21d7260c}





### `public  ~lifetime_binding()` {#classattender_1_1lifetime__binding_1a7dbf35f349728adb06ad44255e76c3a4}





### `public  lifetime_binding(`[`lifetime_binding`](#classattender_1_1lifetime__binding)` const &) = delete` {#classattender_1_1lifetime__binding_1ac465e1a14b86f876ca4fb4231d07b56c}





### `public `[`lifetime_binding`](#classattender_1_1lifetime__binding)` & operator=(`[`lifetime_binding`](#classattender_1_1lifetime__binding)` const &) = delete` {#classattender_1_1lifetime__binding_1afe4f3c56b0db6a20f9f0838856e4147c}





### `public `[`lifetime_binding`](#classattender_1_1lifetime__binding)` & operator=(`[`lifetime_binding`](#classattender_1_1lifetime__binding)` &&) = delete` {#classattender_1_1lifetime__binding_1a821c5f147c3a1b67d5889b1cff1830d9}





### `public  lifetime_binding(`[`lifetime_binding`](#classattender_1_1lifetime__binding)` &&) = delete` {#classattender_1_1lifetime__binding_1a076cee4def7bd1532ca9857a0098ea9b}





### `public `[`request_handler`](#classattender_1_1request__handler)` & get_request_handler()` {#classattender_1_1lifetime__binding_1a8f511e59ca78d11968797ac563f78e9b}





### `public `[`response_handler`](#classattender_1_1response__handler)` & get_response_handler()` {#classattender_1_1lifetime__binding_1a7c66176d7656b39d6f3636876ef50d6e}





# class `managed_io_context` {#classattender_1_1managed__io__context}






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline constexpr managed_io_context()` | 
`public inline constexpr asio::io_service * get_io_service() noexcept` | Returns the encapsulated io_service, for use.
`public  managed_io_context(const `[`managed_io_context`](#classattender_1_1managed__io__context)` &) = delete` | 
`public `[`managed_io_context`](#classattender_1_1managed__io__context)` & operator=(const `[`managed_io_context`](#classattender_1_1managed__io__context)` &) = delete` | 

## Members

### `public inline constexpr managed_io_context()` {#classattender_1_1managed__io__context_1a663c6138b09e622a8d2640b076516fd8}





### `public inline constexpr asio::io_service * get_io_service() noexcept` {#classattender_1_1managed__io__context_1acede316437e4924673adb606a696b1cf}

Returns the encapsulated io_service, for use.

The [managed_io_context](#classattender_1_1managed__io__context) does not get transferred to anything else ever, its just there to combine the io_service with some work / workers. As boost::asio supports thread pools, coroutines, etc.

### `public  managed_io_context(const `[`managed_io_context`](#classattender_1_1managed__io__context)` &) = delete` {#classattender_1_1managed__io__context_1af3bae09cb2fa7bd17ca02e5b50f3e548}





### `public `[`managed_io_context`](#classattender_1_1managed__io__context)` & operator=(const `[`managed_io_context`](#classattender_1_1managed__io__context)` &) = delete` {#classattender_1_1managed__io__context_1ab97dfcb64b442a09071bb5755d8527e2}





# class `memory_session_storage` {#classattender_1_1memory__session__storage}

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

### `public inline virtual void clear()` {#classattender_1_1memory__session__storage_1a16a121f6039c9daabc082f50b7b06284}

Clears all sessions from the storage.



### `public inline virtual uint64_t size()` {#classattender_1_1memory__session__storage_1a8ba37afd89b30f0c56dc5d0b9e0aea90}

Returns the amount of session in the session storage.

> Imlementation might be slow! Do not abuse.

### `public inline virtual std::string create_session()` {#classattender_1_1memory__session__storage_1adc88a013e65497b69290e05b32303e6e}

Create a session and return the id.

DO NOT USE AUTOINCREMENT IDs.

### `public inline virtual void delete_session(std::string const & id)` {#classattender_1_1memory__session__storage_1a7f714d39a126fd34edc705426062eb8c}

Used to kill a specific session.



### `public inline virtual bool get_session(std::string const & id,`[`session`](#classattender_1_1session)` & session)` {#classattender_1_1memory__session__storage_1ada09ffaafcf1dca39037b9354b3cf45d}

Get a session from the storage.

#### Parameters
* `id` The session id. 


* `data` [out] Some sort of session. 





#### Returns
Returns whether the session exists or not.

### `public inline virtual bool set_session(std::string const & id,`[`session`](#classattender_1_1session)` const & session)` {#classattender_1_1memory__session__storage_1aba63fc17576532fa731732eadb15febc}

Get a session from the storage.

#### Parameters
* `id` The session id. 


* `data` Some sort of session. 





#### Returns
Returns whether the session exists or not.

# class `mount_response` {#classattender_1_1mount__response}






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`mount_response`](#classattender_1_1mount__response)` & append(std::string const & field,std::string const & value)` | Appends the specified value to the HTTP response header field.
`public `[`mount_response`](#classattender_1_1mount__response)` & set(std::string const & field,std::string const & value)` | Sets the response�s HTTP header field to value.
`public `[`mount_response`](#classattender_1_1mount__response)` & try_set(std::string const & field,std::string const & value)` | Sets the response�s HTTP header field to value, if not set.
`public void to_response(`[`response_handler`](#classattender_1_1response__handler)` & res) const` | 

## Members

### `public `[`mount_response`](#classattender_1_1mount__response)` & append(std::string const & field,std::string const & value)` {#classattender_1_1mount__response_1a9feb5e121308cec94e3bac07add31a46}

Appends the specified value to the HTTP response header field.

If the header is not already set, it creates the header with the specified value.


#### Parameters
* `field` A header field identifier, such as "Warning" or "Link" 


* `value` A value that is to be appended.





#### Returns
*this for chaining.

### `public `[`mount_response`](#classattender_1_1mount__response)` & set(std::string const & field,std::string const & value)` {#classattender_1_1mount__response_1af052918cd62b6b098059f0d1e7b4d680}

Sets the response�s HTTP header field to value.

#### Parameters
* `field` A header field identifier, such as "Warning" or "Link" 


* `value` A value that is to be appended.





#### Returns
*this for chaining.

### `public `[`mount_response`](#classattender_1_1mount__response)` & try_set(std::string const & field,std::string const & value)` {#classattender_1_1mount__response_1af400a734d0e955d4560195907c2993ad}

Sets the response�s HTTP header field to value, if not set.

#### Parameters
* `field` A header field identifier, such as "Warning" or "Link" 


* `value` A value that is to be appended.





#### Returns
*this for chaining.

### `public void to_response(`[`response_handler`](#classattender_1_1response__handler)` & res) const` {#classattender_1_1mount__response_1aae5d76b04cd41ccfb552852e75ac8a32}





# class `path_part` {#classattender_1_1path__part}






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  path_part(std::string const & part)` | 
`public bool is_parameter() const` | 
`public std::string get_template() const` | 
`public std::regex get_pattern() const` | 
`public bool matches(std::string const & str) const` | 

## Members

### `public  path_part(std::string const & part)` {#classattender_1_1path__part_1a8e3240d3c2373d27ad288096e747ef1f}





### `public bool is_parameter() const` {#classattender_1_1path__part_1a0720d63be44bf1683e79da2daad8ded7}





### `public std::string get_template() const` {#classattender_1_1path__part_1a01756ec35f5105eceff09e22b9f5063b}





### `public std::regex get_pattern() const` {#classattender_1_1path__part_1a1929e0c3d81eba9ca5dfe26ced328707}





### `public bool matches(std::string const & str) const` {#classattender_1_1path__part_1aa476fae6d453fcb032613c3a7b54f853}





# class `request_handler` {#classattender_1_1request__handler}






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

### `public  explicit request_handler(`[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * connection) noexcept` {#classattender_1_1request__handler_1a36b62b6827da41c0c671170d1fd3b775}





### `public  ~request_handler()` {#classattender_1_1request__handler_1a6ee6faef38c05dc8f59bc63525202d93}





### `public `[`request_header`](#classattender_1_1request__header)` get_header() const` {#classattender_1_1request__handler_1a08bbceb5af9b99e4c6064792119346e2}

Returns the request header.

#### Returns
A http request header.

### `public `[`callback_wrapper`](#classattender_1_1callback__wrapper)` & read_body(std::ostream & stream,uint64_t max)` {#classattender_1_1request__handler_1ac29c414c4972f8041e5a7d8a3e7f68be}

Reads tcp-stream contents to the provided sink (in this case an ostream).

This stream must be kept alive until the read operation finishes and fullfill or except is called.

Do not start multiple read operations at the same time! This will crash you!


#### Parameters
* `stream` A stream to write to. This stream must survive until fullfill or except. 


* `max` The maximum amount of bytes to read. If max = 0, there is no limit.

### `public `[`callback_wrapper`](#classattender_1_1callback__wrapper)` & read_body(std::string & str,uint64_t max)` {#classattender_1_1request__handler_1a7b7b32e5603fd96887cc743deb946335}

Reads tcp-stream contents to the provided sink (in this case a string).

This stream must be kept alive until the read operation finishes and fullfill or except is called.

Do not start multiple read operations at the same time! This will crash you!


#### Parameters
* `str` A string to write to. This stream must survive until fullfill or except. 


* `max` The maximum amount of bytes to read. If max = 0, there is no limit.

### `public uint64_t get_read_amount() const` {#classattender_1_1request__handler_1a410d500193d5ec6fc61f25675c26eaae}

Returns the amount of total bytes read in the last read call that was issued.



### `public std::string hostname() const` {#classattender_1_1request__handler_1a4372da263712d217bc74c5272031cd65}

Contains the hostname derived from the Host HTTP header.

When the trust proxy setting does not evaluate to false, this property will instead have the value of the X-Forwarded-Host header field. This header can be set by the client or by the proxy.


#### Returns
Returns host name from header.

### `public std::string ip() const` {#classattender_1_1request__handler_1af05fa1bb41c22184b8d5b1c0b35f3dc2}

Contains the remote IP address of the request.

This ip is taken from the system.


#### Returns
remote ip.

### `public std::string method() const` {#classattender_1_1request__handler_1ac13225c56de28820c93a8479ed3b0dca}

Returns a string corresponding to the HTTP method of the request: GET, POST, PUT, and so on.

#### Returns
request method / verb.

### `public std::string url() const` {#classattender_1_1request__handler_1aa02f2b6b5cd3df1a05f62dc466398e47}

Returns the original request url.

#### Returns
request url.

### `public std::string param(std::string const & key) const` {#classattender_1_1request__handler_1ab911665c6dba49d9485ac8edbda513ec}

Returns parsed path parameters by key.

e.g.: /api/:param1/:param2, :param1 and :param2 are the parameters.


#### Parameters
* `key` A path parameter key. Leading colon can be omitted.





#### Returns
Returns the path part that contains the key.

### `public std::string path() const` {#classattender_1_1request__handler_1a9904dc79e14debe91fe589f49bbb078f}

Contains the path part of the request URL.

#### Returns
Returns a path, such as /api/path

### `public std::string protocol() const` {#classattender_1_1request__handler_1af8e2bfe7dbb18ef2d53ce3bafbfc2d6b}

Returns the underlying protocol.

Will allways be 'http', unless TLS is used, in which case it will be 'https'

### `public boost::optional< std::string > query(std::string const & key) const` {#classattender_1_1request__handler_1ab083215f79b41fd437811ced3617ae1a}

Retrieves a query value for a given key.



### `public bool secure() const` {#classattender_1_1request__handler_1a617e0e4ffe792c064785078168a21833}

Will return whether this is an encrypted connection or not.



### `public boost::optional< std::string > get_header_field(std::string const & key) const` {#classattender_1_1request__handler_1ade96f457e087149d7ceb2d24272b1be9}

Returns a header field from the request header.

e.g.: get_header_field("Host") -> "localhost".


#### Parameters
* `key` The header fields key.





#### Returns
The Header fields value or boost::none.

### `public boost::optional< std::string > get_cookie_value(std::string const & name) const` {#classattender_1_1request__handler_1adcfbf17e2fe1eda1c597c0a4cfb0128f}

Returns a cookie field from the request header.

#### Parameters
* `name` The cookie name.





#### Returns
The cookie value or boost::none.

# class `request_header` {#classattender_1_1request__header}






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

### `public std::string get_path() const` {#classattender_1_1request__header_1a2026943a5f25310c1e3b0329084794d1}





### `public std::string get_method() const` {#classattender_1_1request__header_1a17fd4d293c632a7a75fb463e8beef397}





### `public std::string get_url() const` {#classattender_1_1request__header_1a5562e177c9c545b16d732ba6f75145cf}





### `public std::string get_protocol() const` {#classattender_1_1request__header_1a3a0c7b0e9777a267603395c7f992dbe2}





### `public std::string get_version() const` {#classattender_1_1request__header_1a493f54966dc5abeec9d9abccaa0ffa24}





### `public std::string get_fragment() const` {#classattender_1_1request__header_1a4ce80f2a1c39ea76cf9180a97308066f}





### `public boost::optional< std::string > get_field(std::string const & key) const` {#classattender_1_1request__header_1a2e78cf1ca7bb9f7abe24fc0fb2032b53}





### `public boost::optional< std::string > get_query(std::string const & key) const` {#classattender_1_1request__header_1a572e719c265802fea198afb21fa4c2fe}





### `public boost::optional< std::string > get_cookie(std::string const & name) const` {#classattender_1_1request__header_1aa6e73eeb41f354644c06b1d7e68f1692}





### `public  request_header() = default` {#classattender_1_1request__header_1abd07ea0d8a7d844c89eb2b9054e57763}





### `public  request_header(`[`request_header_intermediate`](#structattender_1_1request__header__intermediate)` const & intermediate)` {#classattender_1_1request__header_1a143ba68331ee4f1a1b7395ac49c7a050}





### `public  request_header(`[`request_header`](#classattender_1_1request__header)` const &) = default` {#classattender_1_1request__header_1aebaf99b0fdecdea76ccd64c03fd50044}





### `public  request_header(`[`request_header`](#classattender_1_1request__header)` &&) = default` {#classattender_1_1request__header_1a38be8e153f3afd63473e9a506b024490}





### `public `[`request_header`](#classattender_1_1request__header)` & operator=(`[`request_header`](#classattender_1_1request__header)` const &) = default` {#classattender_1_1request__header_1a999b590773b6a9ecc1256c067efe1f30}





### `public `[`request_header`](#classattender_1_1request__header)` & operator=(`[`request_header`](#classattender_1_1request__header)` &&) = default` {#classattender_1_1request__header_1a9aa0cc6c11f2224e32258420093839dc}





# class `request_parser` {#classattender_1_1request__parser}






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

### `public  request_parser()` {#classattender_1_1request__parser_1aa8e9ba139d9f83de9a2d2605d65d09a0}





### `public bool feed(`[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * connection)` {#classattender_1_1request__parser_1a100d5355bf8d544422c86e5ca638fa9d}



#### Returns
Returns true if the parser finished parsing the header.

### `public `[`request_header`](#classattender_1_1request__header)` get_header() const` {#classattender_1_1request__parser_1ab8159b1ad495bd8ef3783d22a9e0180c}



#### Returns
Returns the parsed header.

### `public bool finished() const` {#classattender_1_1request__parser_1a5e34b0e5223094b4e85b0b4fb56c6336}



#### Returns
Returns true, if the header end was consumed by the parser.

### `public std::string & get_buffer()` {#classattender_1_1request__parser_1a34a9fba052431ed7ea1ebb3c009a308c}

Returns the header buffer.

The parser will consume from the front and upon finishing, this buffer will contain the rest that potentially contains the body.

### `public std::string read_front(std::size_t length)` {#classattender_1_1request__parser_1adb7c3c8e691ca2a850740607f62f3019}

Returns the first 'length' bytes from the header buffer and remote this from the buffer.

#### Parameters
* `length` The amount of bytes to read and remove. 





#### Returns
Returns the read string. Warning: this might be smaller than 'length'.

### `public bool is_buffer_empty() const` {#classattender_1_1request__parser_1afa8846bbe63c14121a2b89589b671639}



#### Returns
[get_buffer()](#classattender_1_1request__parser_1a34a9fba052431ed7ea1ebb3c009a308c).empty();

### `public boost::optional< std::string > get_field(std::string const & key) const` {#classattender_1_1request__parser_1aea55a748410f7835e3c1790f541af512}



#### Parameters
* `key` A header entry key, such as "Content-Length"





#### Returns
Returns the value associated with the key.

# class `request_router` {#classattender_1_1request__router}






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void add_route(std::string const & method,std::string const & path_template,connected_callback const & callback)` | 
`public void add_route(`[`route`](#classattender_1_1route)` const & r)` | 
`public void mount(std::string const & root_path,std::string const & path_template,mount_callback const & callback,mount_option_set const & supported_methods)` | 
`public boost::optional< `[`route`](#classattender_1_1route)` > find_route(`[`request_header`](#classattender_1_1request__header)` const & header) const` | 

## Members

### `public void add_route(std::string const & method,std::string const & path_template,connected_callback const & callback)` {#classattender_1_1request__router_1a1eaaa32f0326d0b2bc1364606470eecc}





### `public void add_route(`[`route`](#classattender_1_1route)` const & r)` {#classattender_1_1request__router_1a6cf3874851b56879bf521df5d1ca0f36}





### `public void mount(std::string const & root_path,std::string const & path_template,mount_callback const & callback,mount_option_set const & supported_methods)` {#classattender_1_1request__router_1a707d9a700849227b547faf9f4c155242}





### `public boost::optional< `[`route`](#classattender_1_1route)` > find_route(`[`request_header`](#classattender_1_1request__header)` const & header) const` {#classattender_1_1request__router_1a739ce6c99aedba55c99f3e47042031af}





# class `response_handler` {#classattender_1_1response__handler}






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

### `public  explicit response_handler(`[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * connection) noexcept` {#classattender_1_1response__handler_1a081a6f4974db2cd6eb8d3435b6455f78}





### `public  ~response_handler()` {#classattender_1_1response__handler_1ae92658a5c1993826cb14800dfe4973ab}





### `public `[`response_handler`](#classattender_1_1response__handler)` & append(std::string const & field,std::string const & value)` {#classattender_1_1response__handler_1a68067e93b17050cde8c208a3fa99f15f}

Appends the specified value to the HTTP response header field.

If the header is not already set, it creates the header with the specified value.


#### Parameters
* `field` A header field identifier, such as "Warning" or "Link" 


* `value` A value that is to be appended.





#### Returns
*this for chaining.

### `public `[`response_handler`](#classattender_1_1response__handler)` & set(std::string const & field,std::string const & value)` {#classattender_1_1response__handler_1ab0c226d0e1cd60aba5f3819497e54149}

Sets the response�s HTTP header field to value.

#### Parameters
* `field` A header field identifier, such as "Warning" or "Link" 


* `value` A value that is to be appended.





#### Returns
*this for chaining.

### `public `[`response_handler`](#classattender_1_1response__handler)` & status(int code)` {#classattender_1_1response__handler_1a7c6c6e391f8708d3b13578ab61690c43}

Sets the response code.

#### Parameters
* `code` A response code 1xx, 2xx, 3xx, 4xx or 5xx





#### Returns
*this for chaining.

### `public `[`response_handler`](#classattender_1_1response__handler)` & type(std::string const & mime)` {#classattender_1_1response__handler_1a21469326d40898c0766908181eb6c8d3}

Performs a mime type lookup and sets the Content-Type to the appropriate value.

If the string contains a slash, it will just take the parameter "mime" as the type. If the string starts with a dot, it will try to interpret it as a file extension. Otherwise, it will try to find it in a list. This function will throw if no mime type could be matched. Please do note, that the convenience for writing "png" instead of "image/png" results in a much higher computational cost.


#### Parameters
* `mime` A type or a file extension. Examples: .html -> text/html html -> text/html png -> image/png application/json -> application/json json -> application/json





#### Returns
*this for chaining.

### `public void send(std::string const & body)` {#classattender_1_1response__handler_1a62770e8ee91c9bd994cd8e91a2d05a35}

Sends the HTTP response.

After a call to send, the status and header fields can no longer be changed as they will be sent with this function. As this function completes the response, chaining will no longer be possible.

Content-Length will automatically be set, if not previously defined. Content-Type will be set to "text/plain" for this overload.


#### Parameters
* `body` A body to send.

### `public void send(std::vector< char > const & body)` {#classattender_1_1response__handler_1a3734bb380b06c29f75a80b76b0cfa86b}

Sends the HTTP response.

After a call to send, the status and header fields can no longer be changed as they will be sent with this function. As this function completes the response, chaining will no longer be possible.

Content-Length will automatically be set, if not previously defined. Content-Type will be set to "application/octet-stream" for this overload.


#### Parameters
* `body` A body to send.

### `public void send(std::istream & body,std::function< void()> on_finish)` {#classattender_1_1response__handler_1ab06252f61c1f686dec4f5a1bb1c606b0}

Sends the HTTP response.

After a call to send, the status and header fields can no longer be changed as they will be sent with this function. As this function completes the response, chaining will no longer be possible. THE STREAM MUST BE SEEKABLE (some boost iostreams do not). THE STREAM MUST SURVIVE FOR THE ENTIRE CONNECTION.

Content-Length will automatically be set, if not previously defined.


#### Parameters
* `body` A body to send. 


* `on_finish` A callback function, that is called after the send operation finished.

### `public void send_file(std::string const & fileName)` {#classattender_1_1response__handler_1aba269259f2fe83ec7a8704a5e531a127}

Sends the HTTP response.

After a call to send, the status and header fields can no longer be changed as they will be sent with this function. As this function completes the response, chaining will no longer be possible. The stream must provide seek and tell (some boost iostreams do not).

Content-Length will automatically be set, if not previously defined. Content-Type will be deduced from the filename if possible, "application/octet-stream" otherwise.


#### Parameters
* `fileName` A file to open in binary read mode and send.

### `public void send_status(int code)` {#classattender_1_1response__handler_1ad999d67aba98eb35dbba1d960ad49aee}

This function will set the status and send the status message a string in the body.

The code must be supported / known to attender.

Content-Length will automatically be set, if not previously defined. Content-Type will be set to "text" for this overload.


#### Parameters
* `code` A response code 1xx, 2xx, 3xx, 4xx or 5xx

### `public `[`response_handler`](#classattender_1_1response__handler)` & location(std::string const & where)` {#classattender_1_1response__handler_1a69a538f75a4bff873760db6d02344079}

Sets the location http header value to the specified path value.

#### Parameters
* `where` The location to be set in the location header.

### `public `[`response_handler`](#classattender_1_1response__handler)` & links(std::map< std::string, std::string > const & links)` {#classattender_1_1response__handler_1a5ac1718ebd0e5535e2f91629e34aa22f}

Sets the HTTP Link response header entry.

#### Parameters
* `links` a map that maps rel (see documentation of Link header entry) to an url.

### `public `[`response_handler`](#classattender_1_1response__handler)` & redirect(std::string const & where,int code)` {#classattender_1_1response__handler_1adcc5f790f5332d7a52ee7ab87b0dd841}

Performs a redirect to a different url or path.

This only sets the code and "Location" header field. This still has to be completed with an end statement (send, end)


#### Parameters
* `where` Where to redirect to. 


* `code` A response code to send. Defaults to 302.

### `public void end()` {#classattender_1_1response__handler_1ac04d6715b0f1271f028e73a41553027c}

Ends the response process.

Use to quickly end the response without any data. If you need to respond with data, instead use methods such as send and json. As this function completes the response, chaining will no longer be possible.

Do not call this function or any for that matter, after an exception was thrown or the request got finalized by a previous end call. The call to end invalidates all functions on [request_handler](#classattender_1_1request__handler), [response_handler](#classattender_1_1response__handler) and the [tcp_connection](#classattender_1_1tcp__connection) itself.

### `public `[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * get_connection()` {#classattender_1_1response__handler_1a6da8d909326e053751b1a185dee15ecc}

Do NOT use this function! Returns a handle to the underlying connection.



### `public void send_header(write_callback continuation)` {#classattender_1_1response__handler_1a42c5ec6e44524f41b6a70c1bbfb8f43e}

Do NOT use this function! Will send the header and set the "headerSent_" flag.



### `public void set_cookie(`[`cookie`](#classattender_1_1cookie)` ck)` {#classattender_1_1response__handler_1adc9c5f279e82e0c4f8c54cd0650cd655}

Will set a cookie.



# class `response_header` {#classattender_1_1response__header}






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

### `public  response_header()` {#classattender_1_1response__header_1abcdc5a4b76bbf4a495684e7729735d9c}





### `public  response_header(`[`response_header`](#classattender_1_1response__header)` const &) = default` {#classattender_1_1response__header_1a9f3ab7884bf8600b943a2ba95ea5722d}





### `public  response_header(`[`response_header`](#classattender_1_1response__header)` &&) = default` {#classattender_1_1response__header_1ae2d0b53060e772b97e91919072f7ca30}





### `public `[`response_header`](#classattender_1_1response__header)` & operator=(`[`response_header`](#classattender_1_1response__header)` const &) = default` {#classattender_1_1response__header_1aa9e1063d73f71480d0b394ea9cbe3387}





### `public `[`response_header`](#classattender_1_1response__header)` & operator=(`[`response_header`](#classattender_1_1response__header)` &&) = default` {#classattender_1_1response__header_1a5aa4273bed7b62ea6d65ea2bf73bd2fa}





### `public  ~response_header() = default` {#classattender_1_1response__header_1a3967fb1373b4aa6a90cb623c42904a5d}





### `public void set_protocol(std::string const & protocol)` {#classattender_1_1response__header_1af8392040ac957273983d156bfc13d87b}





### `public void set_version(std::string const & version)` {#classattender_1_1response__header_1a51be8a6352c0431aa7485c62af57ebf5}





### `public void set_code(int code)` {#classattender_1_1response__header_1a42173bb11a57c30c882048d457a1d2f7}





### `public void set_message(std::string const & message)` {#classattender_1_1response__header_1a777bdbb4704d27c48cb8d16ad0b6c66d}





### `public void set_field(std::string const & field,std::string const & value)` {#classattender_1_1response__header_1a358b1fd38afb204cdce51de8827cafdf}





### `public void append_field(std::string const & field,std::string const & value)` {#classattender_1_1response__header_1a8aaffc4afec5fac67aae45934dcffe82}





### `public void set_cookie(`[`cookie`](#classattender_1_1cookie)` const & cookie)` {#classattender_1_1response__header_1a148db4c2cce771cc7fe4dd7523d9f3f4}





### `public std::string get_protocol() const` {#classattender_1_1response__header_1a7d2b04168c676fca6f746c3ee1a347d3}





### `public std::string get_version() const` {#classattender_1_1response__header_1a288fbb6b07bace3362f77362693c0978}





### `public int get_code() const` {#classattender_1_1response__header_1acad94fb07d2d6c49e2acc62a46f5ffba}





### `public std::string get_message() const` {#classattender_1_1response__header_1ad140ffd80adf27a7a91d69ce2fc5664d}





### `public boost::optional< std::string > get_field(std::string const & key) const` {#classattender_1_1response__header_1aa808c9127ffda9451fadaef2f5f1a1c1}





### `public bool has_field(std::string const & key) const` {#classattender_1_1response__header_1a7290367efacbeeacc1636f2143c1812c}





### `public std::string to_string() const` {#classattender_1_1response__header_1a6eaf167fbca9fbb63c50df64666e5185}





# class `route` {#classattender_1_1route}






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  route(std::string method,std::string const & path_template,connected_callback const & callback)` | 
`public bool matches(`[`request_header`](#classattender_1_1request__header)` const & header) const` | 
`public std::unordered_map< std::string, std::string > get_path_parameters(std::string const & path) const` | 
`public connected_callback get_callback() const` | 

## Members

### `public  route(std::string method,std::string const & path_template,connected_callback const & callback)` {#classattender_1_1route_1aa942caca6b55b775f0d43a7808eeb847}





### `public bool matches(`[`request_header`](#classattender_1_1request__header)` const & header) const` {#classattender_1_1route_1a0f12d7fa011a94abca1aae141593be90}





### `public std::unordered_map< std::string, std::string > get_path_parameters(std::string const & path) const` {#classattender_1_1route_1afba3498fc958d91e1b858218d41a2dea}





### `public connected_callback get_callback() const` {#classattender_1_1route_1aca4bd030274bf2af4b32153402270dd2}





# class `session` {#classattender_1_1session}






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  session(std::string id)` | 
`public std::string id() const` | 

## Members

### `public  session(std::string id)` {#classattender_1_1session_1a68094fdf8c12e3e4d6170070785f8974}





### `public std::string id() const` {#classattender_1_1session_1a222c7338a51f73580d69edc3486ef8ff}





# class `session_cookie_generator_interface` {#classattender_1_1session__cookie__generator__interface}






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`cookie`](#classattender_1_1cookie)` create_session_cookie() const` | Crates a cookie using the implemented functions of the NVI.
`public std::string create_set_cookie_string() const` | Crates a cookie using the implemented functions of the NVI and directly converts it into a string.
`public virtual  ~session_cookie_generator_interface() = default` | 

## Members

### `public `[`cookie`](#classattender_1_1cookie)` create_session_cookie() const` {#classattender_1_1session__cookie__generator__interface_1af2151324c0bcf7c4414f1f11677a5bf8}

Crates a cookie using the implemented functions of the NVI.



### `public std::string create_set_cookie_string() const` {#classattender_1_1session__cookie__generator__interface_1a2c8d6217333c13c0962731c483778007}

Crates a cookie using the implemented functions of the NVI and directly converts it into a string.



### `public virtual  ~session_cookie_generator_interface() = default` {#classattender_1_1session__cookie__generator__interface_1a433b121b0fcf6d1165d9df41070ef8b3}





# class `session_data` {#classattender_1_1session__data}






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string serialize()` | 
`public void deserialize(std::string const & data)` | 
`public virtual  ~session_data() = default` | 

## Members

### `public std::string serialize()` {#classattender_1_1session__data_1a4d23d1d19259c5a1362c1bdf323ccd8e}





### `public void deserialize(std::string const & data)` {#classattender_1_1session__data_1a541e8f109ab277d00b65ab5b40cc32a8}





### `public virtual  ~session_data() = default` {#classattender_1_1session__data_1a27ada660ae8218e5f2a6ee572c839ea7}





# class `session_manager` {#classattender_1_1session__manager}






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

### `public  session_manager(std::unique_ptr< `[`session_storage_interface`](#classattender_1_1session__storage__interface)` > session_storage)` {#classattender_1_1session__manager_1aaa470ac4ba4ce73fb1f01d4c351ca9a3}





### `public template<typename SessionT>`  <br/>`inline session_state load_session(std::string const & session_cookie_name,SessionT & session,`[`request_handler`](#classattender_1_1request__handler)` * req)` {#classattender_1_1session__manager_1a9f7a5045e6e3f06ecf7e9c502623d9f6}





### `public template<typename SessionT>`  <br/>`inline SessionT make_session()` {#classattender_1_1session__manager_1afa5e9fe54f994024279084b09923973b}





### `public template<typename SessionT>`  <br/>`inline void save_session(SessionT const & session)` {#classattender_1_1session__manager_1a1835c1eb0894bae4065141de3bf52f3f}





### `public template<typename SessionT>`  <br/>`inline void save_session(boost::optional< SessionT > const & session)` {#classattender_1_1session__manager_1a10d255b5bff7d6d43d29afc745058a0a}





### `public template<typename SessionT>`  <br/>`inline void terminate_session(SessionT const & session)` {#classattender_1_1session__manager_1a9de789789910b4ec169d4ad5c070728d}





### `public template<typename SessionT>`  <br/>`inline void terminate_session(boost::optional< SessionT > const & session)` {#classattender_1_1session__manager_1a2166bab326487c8d68e0a1222873e5ab}





# class `session_storage_interface` {#classattender_1_1session__storage__interface}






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

### `public void clear()` {#classattender_1_1session__storage__interface_1a62e520ed4c78be91e09357b2383b69f9}

Clears all sessions from the storage.



### `public uint64_t size()` {#classattender_1_1session__storage__interface_1a335b7ad32dff997dac6f41c0e58392b5}

Returns the amount of session in the session storage.

> Imlementation might be slow! Do not abuse.

### `public std::string create_session()` {#classattender_1_1session__storage__interface_1a1609464c610d61a7b38e70c9d655cc58}

Create a session and return the id.

DO NOT USE AUTOINCREMENT IDs.

### `public void delete_session(std::string const & id)` {#classattender_1_1session__storage__interface_1af74152be12c8a6da72716ebabee6f30b}

Used to kill a specific session.



### `public bool get_session(std::string const & id,`[`session`](#classattender_1_1session)` & session)` {#classattender_1_1session__storage__interface_1a92a8f1cc7e0084500588d0067edc7e8e}

Get a session from the storage.

#### Parameters
* `id` The session id. 


* `data` [out] Some sort of session. 





#### Returns
Returns whether the session exists or not.

### `public bool set_session(std::string const & id,`[`session`](#classattender_1_1session)` const & session)` {#classattender_1_1session__storage__interface_1abd71ec09eb77e6ca2b31ddb8e3e92117}

Get a session from the storage.

#### Parameters
* `id` The session id. 


* `data` Some sort of session. 





#### Returns
Returns whether the session exists or not.

### `public virtual  ~session_storage_interface() = default` {#classattender_1_1session__storage__interface_1a59e7d296ea6958894d401e5702c4182e}





# class `ssl_context_interface` {#classattender_1_1ssl__context__interface}






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public boost::asio::ssl::context * get_ssl_context()` | 
`public inline virtual  ~ssl_context_interface()` | 

## Members

### `public boost::asio::ssl::context * get_ssl_context()` {#classattender_1_1ssl__context__interface_1a7a824493565ae36b88f265dddc25c99d}





### `public inline virtual  ~ssl_context_interface()` {#classattender_1_1ssl__context__interface_1a6532235911edca39185cbb84dc55aef4}





# class `ssl_example_context` {#classattender_1_1ssl__example__context}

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

### `public  ssl_example_context(std::string const & private_key_file,std::string const & certificate_file,std::string passphrase)` {#classattender_1_1ssl__example__context_1aabf328ce5fe4a5b7a4c2feb787b6fba5}





### `public  ssl_example_context(std::string const & private_key_file,std::string const & certificate_file,password_callback_type passphrase_provider)` {#classattender_1_1ssl__example__context_1a20f8ee8fecfdc1ec4da45f8ec04f4f24}





### `public  ssl_example_context(std::string const & private_key_file,std::string const & certificate_file)` {#classattender_1_1ssl__example__context_1a40af82bfd256bafa775d879f14a4bc58}





### `public  ~ssl_example_context() = default` {#classattender_1_1ssl__example__context_1a6a938266bbdeaa740f1973145adbee6d}





### `public virtual boost::asio::ssl::context * get_ssl_context()` {#classattender_1_1ssl__example__context_1a16c5c3bd44cdb28a1f1857cf083e3e36}





# class `tcp_basic_server` {#classattender_1_1tcp__basic__server}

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

### `public  tcp_basic_server(asio::io_service * service,error_callback on_error,`[`settings`](#structattender_1_1settings)` setting)` {#classattender_1_1tcp__basic__server_1addea31a3b6670d7906859c371b79212c}

Creates a [tcp_basic_server](#classattender_1_1tcp__basic__server).

#### Parameters
* `the` boost::asio::io_service. Every server needs to know it's io_service (see boost asio documentation) 


* `error_callback` The error callback is called whenever an exception is thrown somewhere inside the server or connection internals. The affected connection will be closed, or the server stopped, if thrown outside of a connection context. 


* `settings` The settings of the server. 





**See also**: [attender::settings](#structattender_1_1settings)

### `public  ~tcp_basic_server()` {#classattender_1_1tcp__basic__server_1a78d17385950e40df4ca9a73b2f4829a1}

Destructor.



### `public virtual void start(std::string const & port,std::string const & host)` {#classattender_1_1tcp__basic__server_1a1730a51e02c18297068233d757b922ea}

Starts the server on the port (0-65536 or "http", abides boost asio behaviour) on the interface "host".

#### Parameters
* `port` The port to bind to. 


* `host` The target interface. "0.0.0.0" is the default value meaning, that it shall bind on any interface.

### `public virtual void stop()` {#classattender_1_1tcp__basic__server_1ae60cec0ac4ed48dc03b5433221b82af1}

Stops the server and terminates all connections.

What happens to connections amidst transactions is undefined. Operations will be aborted and streams closed.

### `public virtual `[`settings`](#structattender_1_1settings)` get_settings() const` {#classattender_1_1tcp__basic__server_1ad2f0fde9bcb7a3cc851175f9b93634b1}

Returns a copy of the server settings.



### `public void get(std::string const & path_template,connected_callback const & on_connect)` {#classattender_1_1tcp__basic__server_1ae0f4d999c81aeb8e5e1465e3ab36767f}

Will add a routing for get requests.

#### Parameters
* `path_template` A template for paths. These templates will be parsed and if a match occurs in a request, the routing will be used. 


* `connect_callback` A callback which gets called upon a request is received, that matches the path_template.

### `public void put(std::string const & path_template,connected_callback const & on_connect)` {#classattender_1_1tcp__basic__server_1a7a41c368c9030461ed76157dfa983c13}

Will add a routing for put requests.

#### Parameters
* `path_template` A template for paths. These templates will be parsed and if a match occurs in a request, the routing will be used. 


* `connect_callback` A callback which gets called upon a request is received, that matches the path_template.

### `public void post(std::string const & path_template,connected_callback const & on_connect)` {#classattender_1_1tcp__basic__server_1a5c36fe197fbb76fef9064f92dc6a6da7}

Will add a routing for post requests.

#### Parameters
* `path_template` A template for paths. These templates will be parsed and if a match occurs in a request, the routing will be used. 


* `connect_callback` A callback which gets called upon a request is received, that matches the path_template.

### `public void head(std::string const & path_template,connected_callback const & on_connect)` {#classattender_1_1tcp__basic__server_1ac8f69b25cc22da9577fd717c2d9f3ee4}

Will add a routing for head requests.

#### Parameters
* `path_template` A template for paths. These templates will be parsed and if a match occurs in a request, the routing will be used. 


* `connect_callback` A callback which gets called upon a request is received, that matches the path_template.

### `public void delete_(std::string const & path_template,connected_callback const & on_connect)` {#classattender_1_1tcp__basic__server_1a3850ea5302dd4d71e2e02bb3f5613da2}

Will add a routing for delete_ requests.

#### Parameters
* `path_template` A template for paths. These templates will be parsed and if a match occurs in a request, the routing will be used. 


* `connect_callback` A callback which gets called upon a request is received, that matches the path_template.

### `public void options(std::string const & path_template,connected_callback const & on_connect)` {#classattender_1_1tcp__basic__server_1afc8c7ccdf460b7c4e960a80cb8af9f54}

Will add a routing for options requests.

#### Parameters
* `path_template` A template for paths. These templates will be parsed and if a match occurs in a request, the routing will be used. 


* `connect_callback` A callback which gets called upon a request is received, that matches the path_template.

### `public void connect(std::string const & path_template,connected_callback const & on_connect)` {#classattender_1_1tcp__basic__server_1a0ead4545f090af08f381df361260fd68}

Will add a routing for connect requests.

#### Parameters
* `path_template` A template for paths. These templates will be parsed and if a match occurs in a request, the routing will be used. 


* `connect_callback` A callback which gets called upon a request is received, that matches the path_template.

### `public void route(std::string const & route_name,std::string const & path_template,connected_callback const & on_connect)` {#classattender_1_1tcp__basic__server_1a3d3d912b4db2cae3e640734c37926d12}

Will add a routing for a custom requests method string (they cannot contain spaces).

#### Parameters
* `path_template` A template for paths. These templates will be parsed and if a match occurs in a request, the routing will be used. 


* `connect_callback` A callback which gets called upon a request is received, that matches the path_template.

### `public virtual `[`connection_manager`](#classattender_1_1connection__manager)` * get_connections()` {#classattender_1_1tcp__basic__server_1a05402a7029beac234c1218d569dd9803}

Returns a pointer to the connection manager.

It holds all active connections.


#### Returns
Returns a pointer to the [connection_manager](#classattender_1_1connection__manager).

### `public void mount(std::string const & root_path,std::string const & path_template,mount_callback const & on_connect,mount_option_set const & supported_methods)` {#classattender_1_1tcp__basic__server_1a6ad8961e777e51856e46fb99c48567c2}

mounts a path on the local system, so it can be accessed by http requests.

Any requests on that path will result in corresponding actions that can be enabled or disabled.

BY DEFAULT, ONLY GET, HEAD AND OPTIONS ARE ENABLED. A get request will load and transfer the file if it exists, 404 is returned otherwise. A put/post will create a file and fill it with the sent data. A delete request will delete the file specified A head request will only read file properties, but not transfer the file. An options request will reply with "get, put, post, delete, head" A connect request, or any other custom request, will not be routed.

The on_connect handler will be called prior to the execution, so the option exists to deny or abort request. After the handler finished, the return value will be checked. A return value of false will mean, that the connection is to be aborted. Do not close the connection on your or do a send operation on it.

All requests will be jailed to the path, but include subdirectories, except if disabled.


#### Parameters
* `root_path` The path to jail to. 


* `path_template` Presume root_path is /home/user/bla and path_template is /home, then requests to /home will be redirected to /home/user/bla 


* `on_connect` A handler called before executing operations. The handler may return false, if e.g. dubious / unauthorized.

### `protected asio::io_service * service_` {#classattender_1_1tcp__basic__server_1a2eb6a4d00b068325bef5c21e216b661f}





### `protected boost::asio::ip::tcp::acceptor acceptor_` {#classattender_1_1tcp__basic__server_1ad6b388810e96903b60d5f3f6a8d9f64d}





### `protected boost::asio::ip::tcp::endpoint local_endpoint_` {#classattender_1_1tcp__basic__server_1ab1212e39b3945f46578634f83363321a}





### `protected `[`connection_manager`](#classattender_1_1connection__manager)` connections_` {#classattender_1_1tcp__basic__server_1af26a3dd64fab9d78a74bf4a3fcf1e659}





### `protected `[`request_router`](#classattender_1_1request__router)` router_` {#classattender_1_1tcp__basic__server_1a4eeb898ccec6af638d6dc098a55201d7}





### `protected `[`settings`](#structattender_1_1settings)` settings_` {#classattender_1_1tcp__basic__server_1ade8e2ed9920a0088ff2b479e2a16ff7c}





### `protected error_callback on_error_` {#classattender_1_1tcp__basic__server_1a32d5296895513679a4b13b9cd68d6b0c}





### `protected missing_handler_callback on_missing_handler_` {#classattender_1_1tcp__basic__server_1a4ea3ca500a02ca52716575f5cadb32d6}





### `protected void do_accept()` {#classattender_1_1tcp__basic__server_1a5d17cf4a277d30efb60759c5d4574033}





# class `tcp_connection` {#classattender_1_1tcp__connection}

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

### `public  explicit tcp_connection(`[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * parent,boost::asio::ip::tcp::socket && socket)` {#classattender_1_1tcp__connection_1a1c3e10838745af523fac621150a0b335}





### `public  ~tcp_connection() = default` {#classattender_1_1tcp__connection_1a646ceaed4dcc1c6e4b5448204669819d}





### `public virtual void shutdown()` {#classattender_1_1tcp__connection_1ae3b9816733b87be2b42c23a73f7ed09a}





# class `tcp_connection_base` {#classattender_1_1tcp__connection__base}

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

### `public inline  explicit tcp_connection_base(`[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * parent,SocketT * socket)` {#classattender_1_1tcp__connection__base_1a63d76461a4ee472462ac46a590910c35}





### `public inline  explicit tcp_connection_base(`[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * parent,SocketT && socket,SocketT &&)` {#classattender_1_1tcp__connection__base_1a7c97e9132c0007009f516b43c7afdd47}





### `public inline  ~tcp_connection_base()` {#classattender_1_1tcp__connection__base_1a66ebb4835e48e3da7274b146eebd4baa}





### `public inline virtual void start()` {#classattender_1_1tcp__connection__base_1a3c0048d0609a70d1bfa3bae11e1fbc73}

Starts asynchronous reading.



### `public inline virtual void stop()` {#classattender_1_1tcp__connection__base_1a32f3d0be0a4bcded2040cdfe46800868}

Closes the socket and aborts all messaging Also removes the livetime bindings.



### `public template<typename IteratorT>`  <br/>`inline void write(IteratorT && begin,IteratorT && end,write_callback handler)` {#classattender_1_1tcp__connection__base_1a1ba0b969295d06847d255429cc24fdd4}

Gracefully shuts the socket down.

This function writes all the bytes from begin to end onto the stream. The handler function is called when the write operation completes. Do not (!) call write while another write operation is in progress!

### `public inline virtual void write(std::vector< char > const & container,write_callback handler)` {#classattender_1_1tcp__connection__base_1abb7a09d148f99e6299193c9ec8e8eb9e}

This function writes the whole container onto the stream.

The handler function is called when the write operation completes. Do not (!) call write while another write operation is in progress!

### `public inline virtual void write(std::istream & stream,write_callback handler)` {#classattender_1_1tcp__connection__base_1a81f06cef736882723c3a3478149251c8}

This function writes the istream onto the tcp stream.

The handler function is called when the write operation completes. Do not (!) call write while another write operation is in progress!

### `public inline virtual void write(std::string const & string,write_callback handler)` {#classattender_1_1tcp__connection__base_1a9aab89e0fddb80b3242d917654f0d719}

This function writes the string onto the tcp stream.

The handler function is called when the write operation completes. Do not (!) call write while another write operation is in progress!

### `public inline virtual void set_read_callback(read_callback const & new_read_callback)` {#classattender_1_1tcp__connection__base_1aad712e4dc12eb723c9c8d9ebf0d7e989}

Sets the read callback, which is called when a read operation finishes.



### `public inline virtual void read()` {#classattender_1_1tcp__connection__base_1ae538fcc7811465906fe2c1126ccc82c9}

Read more bytes into the buffer.

This will overwrite the buffer.

### `public inline virtual std::size_t ready_count() const` {#classattender_1_1tcp__connection__base_1a96f290f3443e8b203c04f56744e73bcc}

Returns the amount of bytes that remain in the read buffer.

#### Returns
A number of bytes that can be taken from the buffer.

### `public inline virtual buffer_iterator begin() const` {#classattender_1_1tcp__connection__base_1a6abc03a6406cfe59ed21cf641356b6a7}

Returns the beginning of the read buffer.

#### Returns
An iterator to the read buffer.

### `public inline virtual buffer_iterator end() const` {#classattender_1_1tcp__connection__base_1a2799797b1824e7b39878a5ce97591536}

Returns the end of the read buffer.

#### Returns
An iterator to the read buffer.

### `public inline virtual std::vector< char > & get_read_buffer()` {#classattender_1_1tcp__connection__base_1a50d83ce11a60844cc7253ff6db0662e1}

Returns the read buffer.

Used in [request_handler](#classattender_1_1request__handler) class.

### `public inline virtual `[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * get_parent()` {#classattender_1_1tcp__connection__base_1aecf1f2fb9a2ac6c3518b9c5db1646d29}

Returns the tcp server behind this tcp connection.

Do not abuse.

### `public inline virtual boost::asio::ip::tcp::socket::lowest_layer_type * get_socket()` {#classattender_1_1tcp__connection__base_1a43dac6aceae311f31c063c4145c47fab}

Return the associated socket.



### `public inline virtual std::string get_remote_address() const` {#classattender_1_1tcp__connection__base_1a48992ff01592676d21fdff06db795337}

Returns the remote host address.

#### Returns
empty string on fail, or address on success.

### `public inline virtual unsigned short get_remote_port() const` {#classattender_1_1tcp__connection__base_1a0cab5a55fa51041d928a3ec7158024da}

Returns the remote host port.

#### Returns
0 on failure, or any other number that is the port (on success).

### `protected `[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * parent_` {#classattender_1_1tcp__connection__base_1a10c43a3ceef0ade99fca338684332595}





### `protected std::unique_ptr< SocketT > socket_` {#classattender_1_1tcp__connection__base_1a92177277d6f4d54d06c2e4803920a271}





### `protected std::vector< char > buffer_` {#classattender_1_1tcp__connection__base_1a585fbbc6980855bb356152035a86d390}





### `protected std::vector< char > write_buffer_` {#classattender_1_1tcp__connection__base_1a374241e58d9e25d93deb6e88e11787d3}





### `protected read_callback read_callback_inst_` {#classattender_1_1tcp__connection__base_1aaece9055e6ea801b741e902de4c02248}





### `protected std::size_t bytes_ready_` {#classattender_1_1tcp__connection__base_1a7eb297a1c2336e43304f071d3426ae49}





### `protected boost::asio::deadline_timer read_timeout_timer_` {#classattender_1_1tcp__connection__base_1accddd9ca3ea1e8d6c31eee674635b1cb}





### `protected std::atomic_bool closed_` {#classattender_1_1tcp__connection__base_1a7531655234bc53da1218d9688db62ee9}





### `protected std::unique_ptr< `[`lifetime_binding`](#classattender_1_1lifetime__binding)` > kept_alive_` {#classattender_1_1tcp__connection__base_1a5f2ba3f22e7f30c80af286d86f292c6f}





# class `tcp_connection_interface` {#classattender_1_1tcp__connection__interface}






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

### `public void start()` {#classattender_1_1tcp__connection__interface_1a607e1d893cdcbd85040ac7ba62127038}





### `public void stop()` {#classattender_1_1tcp__connection__interface_1a07559a315094329074a737e3fbce4179}





### `public void shutdown()` {#classattender_1_1tcp__connection__interface_1af03255f8c804b60368ef238940c25f8a}





### `public void read()` {#classattender_1_1tcp__connection__interface_1a8ad458f0be42c7a4dd205476874addc0}





### `public void write(std::istream & stream,write_callback handler)` {#classattender_1_1tcp__connection__interface_1a6456ee7efe8fc1b5da7ba99c8300a117}





### `public void write(std::string const & string,write_callback handler)` {#classattender_1_1tcp__connection__interface_1aa395ac0227b620fe22b6c32dbccb4700}





### `public void write(std::vector< char > const & container,write_callback handler)` {#classattender_1_1tcp__connection__interface_1a6608471871c68f01820b6e84f9e94257}





### `public std::size_t ready_count() const` {#classattender_1_1tcp__connection__interface_1a92410f081a9f97fad00dfe9d86a5b0a4}





### `public buffer_iterator begin() const` {#classattender_1_1tcp__connection__interface_1ad4d2e3fdc399da76d2785a1516ef7d6b}





### `public buffer_iterator end() const` {#classattender_1_1tcp__connection__interface_1a19082bd2fc7c8f2775bf2141781c83f0}





### `public std::vector< char > & get_read_buffer()` {#classattender_1_1tcp__connection__interface_1a400e2cdf82a20b44aaed9a823f2b7b45}





### `public std::string get_remote_address() const` {#classattender_1_1tcp__connection__interface_1af431b076b9acf2ee52db9995b0c25911}





### `public unsigned short get_remote_port() const` {#classattender_1_1tcp__connection__interface_1a3f280af44350889cfd790f8c12467cae}





### `public `[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * get_parent()` {#classattender_1_1tcp__connection__interface_1a8bb76d2395aa0c56204724d13a753f2f}





### `public void set_read_callback(read_callback const & new_read_callback)` {#classattender_1_1tcp__connection__interface_1a68e82b02ba898c3311e4637730709604}





### `public boost::asio::ip::tcp::socket::lowest_layer_type * get_socket()` {#classattender_1_1tcp__connection__interface_1a3db32d6dfb6ef6f414ce4da2c7467646}





### `public virtual  ~tcp_connection_interface() = default` {#classattender_1_1tcp__connection__interface_1af692e156ac07796a004957bed4cf94e1}





### `public `[`response_handler`](#classattender_1_1response__handler)` & get_response_handler()` {#classattender_1_1tcp__connection__interface_1af48a365f5f57f4fe775a5ca4b2c4f1d3}





### `public `[`request_handler`](#classattender_1_1request__handler)` & get_request_handler()` {#classattender_1_1tcp__connection__interface_1adaceafe61209d47919567df2eb306d65}





# class `tcp_read_sink` {#classattender_1_1tcp__read__sink}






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

### `public  tcp_read_sink()` {#classattender_1_1tcp__read__sink_1a8aaae60c59594080151a74210ec76ddf}



#### Parameters
* `max_bytes` The parameter configures the maximum amount of bytes that this sink accepts. If this number is exceeded,

### `public virtual  ~tcp_read_sink() = default` {#classattender_1_1tcp__read__sink_1a7a7405fbc6e062f5544fa691f2a41907}





### `public uint64_t write(const char * data,uint64_t size)` {#classattender_1_1tcp__read__sink_1ab7e13275f6896207c65ef0248182698c}



#### Parameters
* `data` The data to write to the sink 


* `size` The amount of bytes to write to the sink.





#### Returns
Returns the actual amount of bytes written to the sink.

### `public uint64_t write(std::vector< char > const & buffer,uint64_t amount)` {#classattender_1_1tcp__read__sink_1a819084df2186b6c9471ad68ff139bef1}



#### Parameters
* `buffer` The data to write to the sink. 


* `amount` The amount of bytes to write to the sink.





#### Returns
Returns the actual amount of bytes written to the sink.

### `public uint64_t get_total_bytes_written() const` {#classattender_1_1tcp__read__sink_1a80556e25fb6fda97b82a2d6ca6624bc8}



#### Returns
Returns the total amount of bytes that were written using this particular sink instance.

### `protected uint64_t written_bytes_` {#classattender_1_1tcp__read__sink_1ab604f26a96f606f63d073a0f837fc994}





# class `tcp_secure_connection` {#classattender_1_1tcp__secure__connection}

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

### `public  explicit tcp_secure_connection(`[`tcp_server_interface`](#classattender_1_1tcp__server__interface)` * parent,ssl_socket_type * socket)` {#classattender_1_1tcp__secure__connection_1a938f147a36df3e54d4e5d354dc790648}





### `public inline  ~tcp_secure_connection()` {#classattender_1_1tcp__secure__connection_1af6c124e7b090de9b4e90aabb9dff46dc}





### `public virtual void shutdown()` {#classattender_1_1tcp__secure__connection_1acbc1afd3f1998ad2afcc07e5a11091e9}





### `public ssl_socket_type * get_secure_socket()` {#classattender_1_1tcp__secure__connection_1a47133fa3094f6298536d51d574bee8ed}





# class `tcp_secure_server` {#classattender_1_1tcp__secure__server}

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

### `public  tcp_secure_server(asio::io_service * service,std::unique_ptr< `[`ssl_context_interface`](#classattender_1_1ssl__context__interface)` > context,error_callback on_error,`[`settings`](#structattender_1_1settings)` setting)` {#classattender_1_1tcp__secure__server_1a5f0d0aafdd1a2bc12ce1d3e670fe6e35}





### `public  ~tcp_secure_server() = default` {#classattender_1_1tcp__secure__server_1a4f925b7bc108dd9a85846977272673c9}





### `protected virtual void do_accept()` {#classattender_1_1tcp__secure__server_1a92323c03fb4906a1579366e274ce15fd}





# class `tcp_server` {#classattender_1_1tcp__server}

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

### `public  tcp_server(asio::io_service * service,error_callback on_error,`[`settings`](#structattender_1_1settings)` setting)` {#classattender_1_1tcp__server_1adb3b9bf3d29efeab72a6ac08cfdbfd08}





### `public  ~tcp_server() = default` {#classattender_1_1tcp__server_1ad41a4ea915d5e39168210919577196ca}





### `protected virtual void do_accept()` {#classattender_1_1tcp__server_1aa95044e559ef398d1a5e6d4f392f83dd}





# class `tcp_server_interface` {#classattender_1_1tcp__server__interface}






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual  ~tcp_server_interface() = default` | 
`public void start(std::string const & port,std::string const & host)` | 
`public void stop()` | 
`public `[`settings`](#structattender_1_1settings)` get_settings() const` | 
`public `[`connection_manager`](#classattender_1_1connection__manager)` * get_connections()` | 

## Members

### `public virtual  ~tcp_server_interface() = default` {#classattender_1_1tcp__server__interface_1aa8b0d8cc10bb213ea94d9dd54a671c85}





### `public void start(std::string const & port,std::string const & host)` {#classattender_1_1tcp__server__interface_1ab51f11fb314b7bb245f0e028badcbf24}





### `public void stop()` {#classattender_1_1tcp__server__interface_1a4c944e7d6379f804847f9ab1e5472f39}





### `public `[`settings`](#structattender_1_1settings)` get_settings() const` {#classattender_1_1tcp__server__interface_1a0c5c9462b859814a4c9c3bbf64b1b06e}





### `public `[`connection_manager`](#classattender_1_1connection__manager)` * get_connections()` {#classattender_1_1tcp__server__interface_1a46d69568f43b7ef914fde649ecb7edb1}





# class `tcp_stream_device` {#classattender_1_1tcp__stream__device}






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  tcp_stream_device(`[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * connection)` | 
`public inline std::streamsize read(char_type * s,std::streamsize n)` | 

## Members

### `public inline  tcp_stream_device(`[`tcp_connection_interface`](#classattender_1_1tcp__connection__interface)` * connection)` {#classattender_1_1tcp__stream__device_1a094e42431bac3e0f6e326767a18028c4}





### `public inline std::streamsize read(char_type * s,std::streamsize n)` {#classattender_1_1tcp__stream__device_1ae89c9fc114a32208e0b5f67cba519c3f}





# class `tcp_stream_sink` {#classattender_1_1tcp__stream__sink}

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

### `public  explicit tcp_stream_sink(std::ostream * sink)` {#classattender_1_1tcp__stream__sink_1af0cee779656f2efd3eda276dffa17fbe}





### `public virtual uint64_t write(const char * data,uint64_t size)` {#classattender_1_1tcp__stream__sink_1a243ed1292198c036b020f0c97ae7da68}



#### Parameters
* `data` The data to write to the sink 


* `size` The amount of bytes to write to the sink.





#### Returns
Returns the actual amount of bytes written to the sink.

### `public virtual uint64_t write(std::vector< char > const & buffer,uint64_t amount)` {#classattender_1_1tcp__stream__sink_1aaa32ae50d6445ee6ef251ed91ab1208c}



#### Parameters
* `buffer` The data to write to the sink. 


* `amount` The amount of bytes to write to the sink.





#### Returns
Returns the actual amount of bytes written to the sink.

# class `tcp_string_sink` {#classattender_1_1tcp__string__sink}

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

### `public  explicit tcp_string_sink(std::string * sink)` {#classattender_1_1tcp__string__sink_1a099a50064c5eb1410c07ebc65b8b8d87}





### `public uint64_t write(const char * data,std::size_t size)` {#classattender_1_1tcp__string__sink_1ac8ccf550b7f43105c24c6b701226d22d}





### `public uint64_t write(std::vector< char > const & buffer,std::size_t amount)` {#classattender_1_1tcp__string__sink_1afb0a3ea3d2fb9d57249bc5ca448e5e89}





# class `thread_pooler` {#classattender_1_1thread__pooler}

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

### `public  thread_pooler(asio::io_service * context,std::size_t thread_count)` {#classattender_1_1thread__pooler_1ab66154676277f7737d3d1b4eb7c0e0dc}





### `public  ~thread_pooler()` {#classattender_1_1thread__pooler_1aba73c9319b116d8bf552f90842352961}





### `protected virtual void setup_impl()` {#classattender_1_1thread__pooler_1a8f5a25a95f154b4b2152ab480258f1b9}

Setups the [async_model](#classattender_1_1async__model).

Must be overridden by the deriving class. The subclass can decide to call this by default on construction. There may be instances however, where setup on construction is undesirable, or impossible.

### `protected virtual void teardown_impl()` {#classattender_1_1thread__pooler_1a9182bf8cba6031428b8c4028b59c7f02}

Tears down the internals.



# class `uuid_session_cookie_generator` {#classattender_1_1uuid__session__cookie__generator}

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

### `public  uuid_session_cookie_generator(bool secure,bool http_only,uint64_t max_age,std::string domain)` {#classattender_1_1uuid__session__cookie__generator_1a10602bc742c49340f7cd2c4c95d53648}

UUID session generator using the given options.

#### Parameters
* `secure` Secure cookies can only be used over SSL. Note: Never use identifying cookies without SSL. 


* `http_only` Cookie only available to http client, not to scripts, such as JavaScript. 


* `max_age` The maximum age of the session cookie. 


* `domain` the domain this cookie is valid for.

### `public  uuid_session_cookie_generator(bool secure,uint64_t max_age,bool http_only,std::string domain)` {#classattender_1_1uuid__session__cookie__generator_1a6e15ff14dd0000a5eb67a6a6651c35f2}

UUID session generator using the given options.

#### Parameters
* `secure` Secure cookies can only be used over SSL. Note: Never use identifying cookies without SSL. 


* `http_only` Cookie only available to http client, not to scripts, such as JavaScript. 


* `max_age` The maximum age of the session cookie. 


* `domain` the domain this cookie is valid for.

# struct `header_limitations_error` {#structattender_1_1header__limitations__error}

```
struct header_limitations_error
  : public runtime_error
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public template<typename T>`  <br/>`inline  header_limitations_error(T && msg)` | 

## Members

### `public template<typename T>`  <br/>`inline  header_limitations_error(T && msg)` {#structattender_1_1header__limitations__error_1ab8f74fdf599ec6cfc11d2450b50d886c}





# struct `request_header_intermediate` {#structattender_1_1request__header__intermediate}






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

### `public std::string method` {#structattender_1_1request__header__intermediate_1a8722137acc92f96ff11954907f02d35b}





### `public std::string url` {#structattender_1_1request__header__intermediate_1ac6966a43233b0749403fec5f00eff7b1}





### `public std::string protocol` {#structattender_1_1request__header__intermediate_1ab9f2a476a47d46602da4f88df9e4501a}





### `public std::string version` {#structattender_1_1request__header__intermediate_1a74504f052dc318b48078298b574f549d}





### `public std::unordered_map< std::string, std::string > fields` {#structattender_1_1request__header__intermediate_1aa986a7d63bea696236cd807cbf2a80ac}





### `public std::unordered_map< std::string, std::string > cookies` {#structattender_1_1request__header__intermediate_1a37b8184a788331b8681f40f26356bf1a}





# struct `settings` {#structattender_1_1settings}






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public bool trust_proxy` | 

## Members

### `public bool trust_proxy` {#structattender_1_1settings_1a92c095d5563423298cda5438bcb7695e}





# struct `stream_keeper` {#structattender_1_1stream__keeper}






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::istream * stream` | 
`public inline  stream_keeper(std::istream & stream)` | 
`public inline  operator std::istream &()` | 

## Members

### `public std::istream * stream` {#structattender_1_1stream__keeper_1ad34f605ed4386a2cd5a8b857b96b624c}





### `public inline  stream_keeper(std::istream & stream)` {#structattender_1_1stream__keeper_1ab8e6080a6dde3062821f5e1da393d721}





### `public inline  operator std::istream &()` {#structattender_1_1stream__keeper_1ad920547b1a4fc65a6c431a1b7e7abf31}





# struct `uuid_generator` {#structattender_1_1uuid__generator}






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

