# Functions

## async_price_converter

### Signature

```cpp
pplx::task<web::http::http_response> async_price_converter(const price_converter_request& request);
```

Take a request **const price_converter_request& request** and return a asynchronous task with an **web::http::http_response**

### Usage

```cpp
 const price_converter_request request{.base_currency_id = "BTC", .quote_currency_id = "USD"};
 async_price_converter(request)
            .then([](web::http::http_response resp) {
                 //! Handle Answer here
             }).then(&handle_exception_pplx_task);
```