# class `string_source` 

```
class string_source
  : public attendee::upload_source
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  string_source(std::string const & str)` | 
`public virtual std::size_t fetch(char * buffer,std::size_t amount)` | This function gets called when the upload requests more data.
`public virtual std::size_t size()` | Returns the size of the entirety to upload.

## Members


---
#### `public  string_source(std::string const & str)` 





---
#### `public virtual std::size_t fetch(char * buffer,std::size_t amount)` 

This function gets called when the upload requests more data.

Read data from whatever source and write at maximum "amount" to "buffer". Return the amount of bytes that were actually written.

---
#### `public virtual std::size_t size()` 

Returns the size of the entirety to upload.


