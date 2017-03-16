---
# class `response_header` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  response_header()` | 
`public  response_header(`[`response_header`](class-response_header)` const &) = default` | 
`public  response_header(`[`response_header`](class-response_header)` &&) = default` | 
`public `[`response_header`](class-response_header)` & operator=(`[`response_header`](class-response_header)` const &) = default` | 
`public `[`response_header`](class-response_header)` & operator=(`[`response_header`](class-response_header)` &&) = default` | 
`public  ~response_header() = default` | 
`public void set_protocol(std::string const & protocol)` | 
`public void set_version(std::string const & version)` | 
`public void set_code(int code)` | 
`public void set_message(std::string const & message)` | 
`public void set_field(std::string const & field,std::string const & value)` | 
`public void append_field(std::string const & field,std::string const & value)` | 
`public void set_cookie(`[`cookie`](class-cookie)` const & cookie)` | 
`public std::string get_protocol() const` | 
`public std::string get_version() const` | 
`public int get_code() const` | 
`public std::string get_message() const` | 
`public boost::optional< std::string > get_field(std::string const & key) const` | 
`public bool has_field(std::string const & key) const` | 
`public std::string to_string() const` | 

## Members

---
#### `public  response_header()` 





---
#### `public  response_header(`[`response_header`](class-response_header)` const &) = default` 





---
#### `public  response_header(`[`response_header`](class-response_header)` &&) = default` 





---
#### `public `[`response_header`](class-response_header)` & operator=(`[`response_header`](class-response_header)` const &) = default` 





---
#### `public `[`response_header`](class-response_header)` & operator=(`[`response_header`](class-response_header)` &&) = default` 





---
#### `public  ~response_header() = default` 





---
#### `public void set_protocol(std::string const & protocol)` 





---
#### `public void set_version(std::string const & version)` 





---
#### `public void set_code(int code)` 





---
#### `public void set_message(std::string const & message)` 





---
#### `public void set_field(std::string const & field,std::string const & value)` 





---
#### `public void append_field(std::string const & field,std::string const & value)` 





---
#### `public void set_cookie(`[`cookie`](class-cookie)` const & cookie)` 





---
#### `public std::string get_protocol() const` 





---
#### `public std::string get_version() const` 





---
#### `public int get_code() const` 





---
#### `public std::string get_message() const` 





---
#### `public boost::optional< std::string > get_field(std::string const & key) const` 





---
#### `public bool has_field(std::string const & key) const` 





---
#### `public std::string to_string() const` 





