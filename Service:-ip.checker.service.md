# Description

This service verifies that your IP and country are allowed to use the application.

# List of utilities (API)

## is_my_ip_authorized

```cpp 
[[nodiscard]] bool is_my_ip_authorized() const noexcept;
```

Returns true if your public IP authorized by the application, false otherwise.

## my_country_ip

```cpp
[[nodiscard]] QString my_country_ip() const noexcept;
```

Returns as a QString your country id (e.g. FR for France)