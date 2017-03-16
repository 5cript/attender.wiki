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

---
#### `public  uuid_session_cookie_generator(bool secure,bool http_only,uint64_t max_age,std::string domain)` 

UUID session generator using the given options.

#### Parameters
* `secure` Secure cookies can only be used over SSL. Note: Never use identifying cookies without SSL. 


* `http_only` Cookie only available to http client, not to scripts, such as JavaScript. 


* `max_age` The maximum age of the session cookie. 


* `domain` the domain this cookie is valid for.

---
#### `public  uuid_session_cookie_generator(bool secure,uint64_t max_age,bool http_only,std::string domain)` 

UUID session generator using the given options.

#### Parameters
* `secure` Secure cookies can only be used over SSL. Note: Never use identifying cookies without SSL. 


* `http_only` Cookie only available to http client, not to scripts, such as JavaScript. 


* `max_age` The maximum age of the session cookie. 


* `domain` the domain this cookie is valid for.

