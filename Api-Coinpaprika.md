# Functions

## async_price_converter

### Signature

```cpp
pplx::task<web::http::http_response> async_price_converter(const price_converter_request& request);
```

### Usage

```cpp
 async_price_converter(request)
            .then([](web::http::http_response resp) {
                 //! Handle Answer here
             }).then(&handle_exception_pplx_task);
```