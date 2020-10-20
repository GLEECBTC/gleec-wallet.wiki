# Visual Architecture

# Code Architecture

The application is composed of different modules for the source code, each module is distributed in its own folder.

Below is the matrix of the different modules and the associated documentation:

| Module Name | Descriptions                                                                                                                       | Authors  | Contributors | Location                |
|-------------|------------------------------------------------------------------------------------------------------------------------------------|----------|--------------|-------------------------|
| 📤 [API](API-Module)         | Contains all the functions necessary to interact with the different APIs supported by atomicdex-desktop (mm2, coinpaprika, etc...) | [Milerius](https://github.com/Milerius) |              | src/atomicdex/api       |
| 📝 [Config](API-Config)      | Contains all the functions necessary to handle different configs (mm2, coins, wallets...)                                                                                                                                    | [Milerius](https://github.com/Milerius) |              | src/atomicdex/config    |
| 📏 [Constants](API-Constants)   |  Contains the constant values ​​of the code (error code, enums, http code...)                                                                                                                                  | [Milerius](https://github.com/Milerius) |              | src/atomicdex/constants |
| 🗂️ [Data](API-Data)        | Contains the data structure used in differents [models](API-Models).                                                                                                                                   | [Milerius](https://github.com/Milerius) |              | src/atomicdex/data      |
| 🗓️ [Events](API-Events)      | Contains the events that can be received or sent through the application                                                                                                                                   | [Milerius](https://github.com/Milerius) |              | src/atomicdex/events    |
| 💼 [Managers](API-Managers)    | Contains the managers of the application (notifications, wallet) will be merged with the [services](API-Services)                                                                                                                                   | [Milerius](https://github.com/Milerius) |              | src/atomicdex/managers  |
| 🎨 [Models](API-Models)      | Contains all QT models (connects the 3rd and 1st layer)                                                                                                                                   | [Milerius](https://github.com/Milerius) |              | src/atomicdex/models    |
| 📄 [Pages](API-Pages)       |  Represents a page of QT, wrapper around several models                                                                                                                                  | [Milerius](https://github.com/Milerius) |              | src/atomicdex/pages     |
| 🖥️ Platform    |  Contains platform dependend code                                                                                                                                  | [Milerius](https://github.com/Milerius) |              | src/atomicdex/platform  |
| Services    |                                                                                                                                    | [Milerius](https://github.com/Milerius) |              | src/atomicdex/services  |
| Tests       |                                                                                                                                    | [Milerius](https://github.com/Milerius) |              | src/atomicdex/tests     |
| Utilities   |                                                                                                                                    | [Milerius](https://github.com/Milerius) |              | src/atomicdex/utilities |
| Version     |                                                                                                                                    | [Milerius](https://github.com/Milerius) |              | src/atomicdex/version   |
| Widgets     |                                                                                                                                    | [Milerius](https://github.com/Milerius) |              | src/atomicdex/widgets   |