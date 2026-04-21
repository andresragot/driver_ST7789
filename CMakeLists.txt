idf_component_register(
    SRCS "src/Driver_ST7789.cpp"
    INCLUDE_DIRS "include"
    REQUIRES andresragot__driver_lcd esp_lcd esp_driver_spi esp_driver_gpio
)