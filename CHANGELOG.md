# Changelog

All notable changes to this project will be documented in this file.

## [2.1.0] - 2026-12-17

### IMP

* Migrate ESP32 framework from Arduino to ESP-IDF
* Configure RMT symbol buffer and enable ISR-safe operation
* Add native ESP32 RMT LED driver with configurable signal timing
* Disable GPIO interrupts for all PIR sensors and switch to polling mode to eliminate LED flickering
* Add OTA encryption
* Enable `delayed_off` filtering for PIR sensors on steps 13–15
* Adjust LED refresh rate to reduce flickering
* Update CPU temperature monitoring for ESP-IDF compatibility
* Suppress WiFi and ESP-IDF logs to reduce memory usage
* Rename and standardize PIR timing substitutions
* Remove obsolete `led_type` substitution

## [2.0.0] - 2026-03-25

### FEAT

* Add new LED effects
* Add automatic light turn-off delay (adelay_off_init_pir_day / delay_off_init_pir_night) based on sunrise/sunset

### FIX

* Fix light state handling (current_option()) in script_lights.yaml
* Disable reboot on API timeout
* Fix wifi_signal_db attribute reporting

### IMP

* Update LED brightness in real time when changed by the user
* Update LED effect in real time when changed by the user
* Refactor and update LED effects implementation
* Increase CPU frequency to 240 MHz for improved performance
* Reduce flash write interval to 10 minutes for better stability
* Adjust reboot timeout for WiFi/AP
* Move binary_sensor to separate file
* Bump web_server version to 3
* Add additional debug sensors
