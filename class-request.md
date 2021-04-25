# class `request` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  request()` | This constructor creates a request and initializes a curl easy instance.
`public  ~request()` | 
`public  request(`[`request`](class-request)` const &) = delete` | 
`public  request(`[`request`](class-request)` &&) = default` | 
`public `[`request`](class-request)` & operator=(`[`request`](class-request)` const &) = delete` | 
`public `[`request`](class-request)` & operator=(`[`request`](class-request)` &&) = default` | 
`public `[`request`](class-request)` & basic_auth(std::string const & name,std::string const & password)` | Adds a basic authentication header field.
`public `[`request`](class-request)` & accept_encoding(std::string const & encoding)` | Set the Accept-Encoding header.
`public `[`request`](class-request)` & set_header_fields(std::vector< std::pair< std::string, std::string >> const & fields)` | Set a custom header field.
`public `[`request`](class-request)` & enable_auto_referer(bool referer)` | When enabled, libcurl will automatically set the Referer: header field in HTTP requests where it follows a Location: redirect.
`public `[`request`](class-request)` & enable_transfer_encoding(bool transfer_encoding)` | Adds a request for compressed Transfer Encoding in the outgoing HTTP request.
`public `[`request`](class-request)` & follow(bool follow)` | Allow curl to automatically follow redirections (3xx headers).
`public `[`request`](class-request)` & max_redirects(long max)` | Set the maximum amount of redirections.
`public `[`request`](class-request)` & forward_auth(bool forward)` | Set the long gohead parameter to 1L to make libcurl continue to send authentication (user+password) credentials when following locations, even when hostname changed.
`public `[`request`](class-request)` & verify_peer(bool verify)` | Shall ssl peers be verified? CURLOPT_SSL_VERIFYPEER.
`public `[`request`](class-request)` & get(std::string const & url)` | Perform a get request on the URL.
`public `[`request`](class-request)` & sink(std::function< void(char *, std::size_t)> const & sink_fn)` | Setup a sink for get requests.
`public `[`request`](class-request)` & sink(std::string & str)` | Setup a sink for get requests.
`public `[`request`](class-request)` & verb(std::string const & verb)` | Sets CURLOPT_CUSTOMREQUEST, used for other less common http verbs (DELETE, ...).
`public `[`response`](class-response)` perform()` | Finalizes everything and launches request.
`public `[`request`](class-request)` & cookie_string(std::string const & cookies)` | Pass cookies as a string.
`public `[`request`](class-request)` & cookies(std::string const & cookie_file)` | Pass a CURL cookie file.
`public `[`request`](class-request)` & cookie_jar(std::string const & cookie_jar)` | 
`public template<typename SourceT,typename... Args>`  <br/>`inline `[`request`](class-request)` & make_source(Args &&... args)` | When you want to upload data, you will have to provide data to upload somehow.
`public `[`request`](class-request)` & throttle_download(unsigned long long bytes_per_second)` | Throttle download in byte per second.
`public `[`request`](class-request)` & put(std::string const & url)` | Set the method to put on url.
`public `[`request`](class-request)` & post(std::string const & url,bool useChunked)` | Set the method to post on url.
`public CURL * handle()` | Retrieve the handle to the curl instance.
`public `[`request`](class-request)` & url(std::string const & url)` | curlopt set url.
`public `[`request`](class-request)` & verbose()` | Make curl print verbose information.

## Members


---
#### `public  request()` 

This constructor creates a request and initializes a curl easy instance.

Do not continue to use this class, if it caused an error (exception, if not disabled).

---
#### `public  ~request()` 





---
#### `public  request(`[`request`](class-request)` const &) = delete` 





---
#### `public  request(`[`request`](class-request)` &&) = default` 





---
#### `public `[`request`](class-request)` & operator=(`[`request`](class-request)` const &) = delete` 





---
#### `public `[`request`](class-request)` & operator=(`[`request`](class-request)` &&) = default` 





---
#### `public `[`request`](class-request)` & basic_auth(std::string const & name,std::string const & password)` 

Adds a basic authentication header field.

#### Parameters
* `name` The username. 


* `password` The password. 





**Returns**: *this.

---
#### `public `[`request`](class-request)` & accept_encoding(std::string const & encoding)` 

Set the Accept-Encoding header.

Curl will handle simple compressions automatically. 
#### Parameters
* `encoding` "identity" (non-compressed), "deflate" (zlib), "gzip" (gzip), "" (all supported by curl)

---
#### `public `[`request`](class-request)` & set_header_fields(std::vector< std::pair< std::string, std::string >> const & fields)` 

Set a custom header field.



---
#### `public `[`request`](class-request)` & enable_auto_referer(bool referer)` 

When enabled, libcurl will automatically set the Referer: header field in HTTP requests where it follows a Location: redirect.



---
#### `public `[`request`](class-request)` & enable_transfer_encoding(bool transfer_encoding)` 

Adds a request for compressed Transfer Encoding in the outgoing HTTP request.

**See also**: CURLOPT_TRANSFER_ENCODING

---
#### `public `[`request`](class-request)` & follow(bool follow)` 

Allow curl to automatically follow redirections (3xx headers).



---
#### `public `[`request`](class-request)` & max_redirects(long max)` 

Set the maximum amount of redirections.

Only relevant, if follow was called.

---
#### `public `[`request`](class-request)` & forward_auth(bool forward)` 

Set the long gohead parameter to 1L to make libcurl continue to send authentication (user+password) credentials when following locations, even when hostname changed.

Seriously... dont.

---
#### `public `[`request`](class-request)` & verify_peer(bool verify)` 

Shall ssl peers be verified? CURLOPT_SSL_VERIFYPEER.



---
#### `public `[`request`](class-request)` & get(std::string const & url)` 

Perform a get request on the URL.

#### Parameters
* `url` The url to get from. 


* `auto_encode` use curls url encoder on url string for special characters.

---
#### `public `[`request`](class-request)` & sink(std::function< void(char *, std::size_t)> const & sink_fn)` 

Setup a sink for get requests.

#### Parameters
* `sink_fn` A function that gets called each time a piece of data is digestable.

---
#### `public `[`request`](class-request)` & sink(std::string & str)` 

Setup a sink for get requests.

#### Parameters
* `sink_fn` A string that gets appended every time data arrives.

---
#### `public `[`request`](class-request)` & verb(std::string const & verb)` 

Sets CURLOPT_CUSTOMREQUEST, used for other less common http verbs (DELETE, ...).



---
#### `public `[`response`](class-response)` perform()` 

Finalizes everything and launches request.

Returns the error as a curl error.

---
#### `public `[`request`](class-request)` & cookie_string(std::string const & cookies)` 

Pass cookies as a string.

This sets the cookie header. Cannot be repeated and instead overwrites last call.

---
#### `public `[`request`](class-request)` & cookies(std::string const & cookie_file)` 

Pass a CURL cookie file.

This is READ-ONLY. Please read the curl documentation for warnings and security, because cookies will be passed to redirects etc. 
**See also**: [https://curl.haxx.se/libcurl/c/CURLOPT_COOKIEFILE.html](https://curl.haxx.se/libcurl/c/CURLOPT_COOKIEFILE.html)

---
#### `public `[`request`](class-request)` & cookie_jar(std::string const & cookie_jar)` 



**See also**: [https://curl.haxx.se/libcurl/c/CURLOPT_COOKIEJAR.html](https://curl.haxx.se/libcurl/c/CURLOPT_COOKIEJAR.html)

---
#### `public template<typename SourceT,typename... Args>`  <br/>`inline `[`request`](class-request)` & make_source(Args &&... args)` 

When you want to upload data, you will have to provide data to upload somehow.

Derive from [upload_source](class-upload_source) to make a data provider of your own, or use one of the standard ones. usource must be kept alive for as long as the request is running.

---
#### `public `[`request`](class-request)` & throttle_download(unsigned long long bytes_per_second)` 

Throttle download in byte per second.



---
#### `public `[`request`](class-request)` & put(std::string const & url)` 

Set the method to put on url.

#### Parameters
* `url` The url to put to. 


* `auto_encode` use curls url encoder on url string for special characters.

---
#### `public `[`request`](class-request)` & post(std::string const & url,bool useChunked)` 

Set the method to post on url.

Use this after setting a sink or use chunked encoding.


#### Parameters
* `url` The url to post to. 


* `auto_encode` use curls url encoder on url string for special characters.

---
#### `public CURL * handle()` 

Retrieve the handle to the curl instance.

Try not to use, if there are implemented alternatives. No guarantees can be made after a curl instance has been altered for the other functions to do their work properly.

---
#### `public `[`request`](class-request)` & url(std::string const & url)` 

curlopt set url.



---
#### `public `[`request`](class-request)` & verbose()` 

Make curl print verbose information.


