# class `response` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`response`](class-response)` & operator=(`[`response`](class-response)` const &) = delete` | 
`public `[`response`](class-response)` & operator=(`[`response`](class-response)` &&) = default` | 
`public  response(`[`response`](class-response)` const &) = delete` | 
`public  response(`[`response`](class-response)` &&) = default` | 
`public CURLcode result() const` | Returns the curl response code.
`public std::string redirect_url() const` | Returns the url curl would have redirected to, if it were enabled.
`public long long size_downloaded() const` | Returns the amount of bytes downloaded.
`public long long size_uploaded() const` | Returns the amount of bytes uploaded.
`public `[`cookie_proxy`](class-cookie_proxy)` cookies()` | Prepares cookie retrieval and returns range.
`public int code() const` | Returns the server response code.
`public  ~response() = default` | 

## Members


---
#### `public `[`response`](class-response)` & operator=(`[`response`](class-response)` const &) = delete` 





---
#### `public `[`response`](class-response)` & operator=(`[`response`](class-response)` &&) = default` 





---
#### `public  response(`[`response`](class-response)` const &) = delete` 





---
#### `public  response(`[`response`](class-response)` &&) = default` 





---
#### `public CURLcode result() const` 

Returns the curl response code.



---
#### `public std::string redirect_url() const` 

Returns the url curl would have redirected to, if it were enabled.



---
#### `public long long size_downloaded() const` 

Returns the amount of bytes downloaded.



---
#### `public long long size_uploaded() const` 

Returns the amount of bytes uploaded.



---
#### `public `[`cookie_proxy`](class-cookie_proxy)` cookies()` 

Prepares cookie retrieval and returns range.



---
#### `public int code() const` 

Returns the server response code.



---
#### `public  ~response() = default` 




