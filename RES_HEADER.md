### `bool RES_HEADER(const char *key, const char *value)`

### Description

Adds an HTTP header to the response.

### Returns

*true* if successful, *false* if there's no sufficient space in `conn[ci]cust_headers`.

### Example
```source.c++
RES_HEADER("Access-Control-Allow-Origin", "https://example.com");
RES_HEADER("Vary", "Origin");
```
