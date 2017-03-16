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

---
#### `public  explicit tcp_stream_sink(std::ostream * sink)` 





---
#### `public virtual uint64_t write(const char * data,uint64_t size)` 



#### Parameters
* `data` The data to write to the sink 


* `size` The amount of bytes to write to the sink.





#### Returns
Returns the actual amount of bytes written to the sink.

---
#### `public virtual uint64_t write(std::vector< char > const & buffer,uint64_t amount)` 



#### Parameters
* `buffer` The data to write to the sink. 


* `amount` The amount of bytes to write to the sink.





#### Returns
Returns the actual amount of bytes written to the sink.

