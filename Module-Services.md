# What is a service ?

Every service is an ECS system: they are refreshed every frame. Therefore it can be used to continually fetch data or process logic. Moreover, services can provide a set of utilities in order to help the developer.

# Functional scheme
![](https://i.ibb.co/g79kTyY/Module-Services.png)

# List of current services

| Service name | Description |
| ------------ | ----------- |
| mm2.service  | Stores coins informations and updates current balance |
| [ip.checker.service](https://github.com/KomodoPlatform/atomicDEX-Desktop/wiki/Service-ip.checker.service) | Tells if your IP and country are authorized |
| [internet.checker.service](https://github.com/KomodoPlatform/atomicDEX-Desktop/wiki/Service-internet.checker.service) | Checks your internet status |
| ohlc.provider | Updates OHLC status |
| global.provider | Fetches coins prices by using band.provider or coinpaprika.provider services |
| band.provider | Uses Band protocol to fetch coin prices in fiat (not available for every coin) |
| [coinpaprika.provider](https://github.com/KomodoPlatform/atomicDEX-Desktop/wiki/Service-coinpaprika.provider.hpp) | Uses coinpaprika to fetch coin prices in fiat |
| update.checker.service | Refreshes GUI |