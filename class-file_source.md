# class `file_source` 

```
class file_source
  : public attendee::upload_source
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  file_source(std::string const & filename)` | 
`public virtual std::size_t fetch(char * buffer,std::size_t amount)` | Write data from stream into buffers.
`public virtual std::size_t size()` | Returns the size of the entirety to upload.

## Members


---
#### `public  file_source(std::string const & filename)` 





---
#### `public virtual std::size_t fetch(char * buffer,std::size_t amount)` 

Write data from stream into buffers.

Returns gcount.

---
#### `public virtual std::size_t size()` 

Returns the size of the entirety to upload.


