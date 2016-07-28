Welcome to the myhouse wiki!

Компоненты управления

За основу взята платформа [OPENHAB](https://github.com/openhab/openhab/wiki).

Данные в OPENHAB поступают через  привязки элементов управления ([binding of items](https://github.com/openhab/openhab/wiki/Bindings)) и непосредственно на шину событий OPENHAB через механизм [RESTAPI](https://github.com/openhab/openhab/wiki/REST-API).

Используются основные привязки элементов управления для протокола 1Wire и MQTT.

Транспорт 1Wire данных обеспечивает пакет OWFS. 1Wire данные поступают от устройств 1Wire DALLAS и микропроцессоров MICROCHIP с протоколом 1Wire.

Транспорт MQTT данных обеспечивает пакет Mosquitto. MQTT данные поступают от беспроводных устройств на базе чипа NRF24 через шлюз-брокер Ethernet-NRF24.

Транспорт RESTAPI обеспечивается пакетом Tcl  и сервлетом MyRest.Данные RESTAPI поступают через HTTP запросы формируемые в режиме командной строки пакетом Tcl запускаемой периодически пакетом Сron. Этот механизм используется для удаленных коммуникаций (обмена данными) через запросы SMS и SMS оповещения, формируемые пакетом [Gammu-smsd](https://github.com/anaera/myhouse/wiki/Gammu-smsd) для GSM Модема.
Данные RESTAPI так же поступают через HTTP запросы формируемые сервлетом [MyRest](https://github.com/anaera/myhouse/wiki/MyRest) который служит шлюзом для контроллеров [MegaD](http://www.ab-log.ru/smart-house/1-wire-modules/shop).

Управление подключением USB контроллера устройств 1Wire DALLAS и GSM модема осуществляется на основе правил [UDEV](https://github.com/anaera/myhouse/wiki/udev.conf) и [USB_MODESWITCH](https://github.com/anaera/myhouse/wiki/usb_modeswitch).

Ethernet устройства  конфигурируются isc-dhcp-server.
