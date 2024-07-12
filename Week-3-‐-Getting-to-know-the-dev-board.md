Goal:
* get to know the development environment and board, read manual and datasheets
* test the I2C communication and temperature sensor
* run various examples
* write down issues, things that are not clear in the documentation, steps taken to run everything, other resources used!
* fix wiki access for Vlad or find workaround

# I2C communication
* make sure the board is powered off, connect temperature sensor using provided cable
* start https://github.com/espressif/esp-idf/tree/master/examples/peripherals/i2c/i2c_tools on board
* see if sensor is detected via `i2cdetect` command (address should be 0x76/0x77)
* check I2C communication with sensor is working by reading the fixed value register (see sensor datasheet for information)
* try to read raw temperature/humidity values via `i2cget`. Check if values make sense.

# Run other examples
(will update this in the following days)
* ADC - try to use "GPI39 is connected to measure external power supply voltage"
* Ethernet - iperf example https://github.com/espressif/esp-idf/tree/master/examples/ethernet/iperf
* MQTT - https://github.com/espressif/esp-idf/tree/master/examples/protocols/mqtt
* GPIO 
    * next time we meet at the office
    * will exercise some soldering and then solder pins to the boards. Then connect some simple circuits and test them.

# Resources
* https://www.olimex.com/Products/IoT/ESP32/ESP32-POE-ISO/open-source-hardware -> check documents section on page
* https://www.olimex.com/Products/Modules/Sensors/MOD-BME280/open-source-hardware -> check documents section on page
* ADC: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/adc_continuous.html
* Ethernet: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/network/esp_eth.html
* MQTT: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/protocols/mqtt.html
* GPIO: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/gpio.html?highlight=gpio
