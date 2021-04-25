# class `stream_source` 

```
class stream_source
  : private attendee::upload_source
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  stream_source(std::istream * stream)` | Pass some sort of istream.
`public virtual std::size_t fetch(char * buffer,std::size_t amount)` | Write data from stream into buffers.
`public virtual std::size_t size()` | Returns the size of the entirety to upload.

## Members


---
#### `public  stream_source(std::istream * stream)` 

Pass some sort of istream.



---
#### `public virtual std::size_t fetch(char * buffer,std::size_t amount)` 

Write data from stream into buffers.

Returns gcount.

---
#### `public virtual std::size_t size()` 

Returns the size of the entirety to upload.


