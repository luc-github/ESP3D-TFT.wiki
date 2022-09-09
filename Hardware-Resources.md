# Currently these are the TFT boards used in development:

## 3.5inch Panlee ZX3D50CE02S-USRC-4832

<img src="https://user-images.githubusercontent.com/51137582/188320290-6e076a6d-c527-4122-a98c-c886a60a3307.jpg" width="400">
<br>
<img src="https://user-images.githubusercontent.com/51137582/188320300-39db5abb-4862-4c5c-ae45-7d72775e0688.jpg" width="400">

### Features
* [WT32-S3-WROVER-N8R2](https://github.com/luc-github/ESP3D-TFT/blob/main/references/WT32S3WROVERX-5940864.pdf) MCU
* Built-In 8MB FLash and 2MB PSRAM
* 480*320 3.5inch Capacitive Touch TFT ZX3D50C4832I
* [ST7796UI](https://github.com/luc-github/ESP3D-TFT/blob/main/references/ST7796U2_SPEC_V1.0.pdf) TFT Controller
* [FT6336](https://github.com/luc-github/ESP3D-TFT/blob/main/references/FT6236.pdf) Self-Capacitive Touch Panel Controller
* [NS4168](https://github.com/luc-github/ESP3D-TFT/blob/main/references/NS4168.pdf) 2.5W mono class D audio power amplifier that supports I2S
* Micro SD / TF
* USB C (OTG)

### Pins
|ESP Pin|  GPIO   | Description                              |
| ----- | ------- | ---------------------------------------- |
|   1   |  GND    |  Ground                                  |
|   2   |  GPIO04 |  LCD_RESET / TP_RST (LCD / Touch Screen) |
|   3   |  GPIO05 |  TP_SCL (Touch Screen)                   |
|   4   |  GPIO06 |  TP_SDA (Touch Screen)                   |
|   5   |  GPIO07 |  TP_INT (Touch Screen)                   |
|   6   |  EN     |  (Debug Pin 5 / Reset Switch)            |
|   7   |  GPIO15 |  LCD_DB7 (LCD)                           |
|   8   |  GPIO16 |  LCD_DB6 (LCD)                           |
|   9   |  GPIO17 |  LCD_DB5 (LCD)                           |
|   10  |  GPIO18 |  LCD_DB4 (LCD)                           |
|   11  |  GPIO08 |  LCD_DB3 (LCD)                           |
|   12  |  GPIO03 |  LCD_DB2 (LCD)                           |
|   13  |  GPIO46 |  LCD_DB1 (LCD)                           |
|   14  |  GPIO19 |  USB_DN (USB OTG)                        |
|   15  |  GPIO20 |  USB_DP (USB OTG)                        |
|   16  |  GPIO09 |  LCD_DB0 (LCD)                           |
|   17  |  GPIO10 |  EXT_IO1 (Export IO)                     |
|   18  |  GPIO11 |  EXT_IO2 (Export IO)                     |
|   19  |  GPIO12 |  EXT_IO3 (Export IO)                     |
|   20  |  GPIO13 |  EXT_IO4 (Export IO)                     |
|   21  |  GPIO14 |  EXT_IO5 (Export IO)                     |
|   22  |  GPIO21 |  EXT_IO6 (Export IO)                     |
|   23  |  GPIO0  |  BOOT / LCD_RS (Debug Pin 6 / LCD)       |
|   24  |  GPIO47 |  LCD_WR (LCD)                            |
|   25  |  GPIO48 |  LCD_TE (LCD)                            |
|   26  |  VCC    |  +3V3                                    |
|   27  |  GPIO45 |  BL_PWM (LCD Blacklight)                 |
|   28  |  GPIO35 |  LRCK (Audio)                            |
|   29  |  GPIO36 |  BCLK (Audio)                            |
|   30  |  GPIO37 |  DOUT (Audio)                            |
|   31  |  GPIO38 |  SD_DO (MISO SD card)                    |
|   32  |  GPIO39 |  SD_CLK (SD card)                        |
|   33  |  RX0    |  RXD0 3.3V TTL Debug Pin 4               |
|   34  |  TX0    |  TXD0 3.3V TTL Debug Pin 3               |
|   35  |  GPIO40 |  SD_DI (MOSI SD card)                    |
|   36  |  GND    |  Ground                                  |
|   37  |  GPIO41 |  SD_CS (SD card)                         |
|   38  |  GPIO42 |  TXD (RS485)                             |
|   39  |  GPIO02 |  RTS (RS485)                             |
|   40  |  GPIO01 |  RXD (RS485)                             |
|   41  |  GND    |  Ground                                  |


### Links
[Product Information](https://github.com/luc-github/ESP3D-TFT/blob/main/references/Panlee%20-%20ZX3D50CE02S-USRC-4832.pdf) (Including Schematic)

[Aliexpress](https://www.aliexpress.com/item/3256804081022016.html) (WT32-SC01 Plus Version)

***

## 2.8inch ESP32-2432S028R

<img src="https://user-images.githubusercontent.com/51137582/188322075-ea9b43c0-ea2a-434f-8766-47b067f97663.jpg" width="400">
<br>
<img src="https://user-images.githubusercontent.com/51137582/188322082-0d02720f-33c1-44fc-8009-39820fe085e2.jpg" width="400">

### Features
* [ESP-WROOM-32 / ESP32-D0WDQ6](https://github.com/luc-github/ESP3D-TFT/blob/main/references/ESP32-D0WDQ6.pdf) MCU
* Built-In 520KB SRAM
* [Winbond 25Q32JVSIQ](https://github.com/luc-github/ESP3D-TFT/blob/main/references/25Q32JVSSIQ.PDF) 32M-bit / 4M-byte SPI Flash Memory
* 240*320 2.8inch Resistive Touch TFT
* ILI9341 TFT Controller
* [XPT2046](https://github.com/luc-github/ESP3D-TFT/blob/main/references/xpt2046-datasheet.pdf) Touch Screen Controller
* [FM8002A](https://github.com/luc-github/ESP3D-TFT/blob/main/references/8002A.pdf) 2.0 Watt Audio Power Amplifier
* Micro SD / TF
* Micro USB (CH340C)

### Pins
|ESP Pin|  GPIO   | Description                              |
| ----- | ------- | ---------------------------------------- |
|   1   |  GND    |  Ground                                  |
|   2   |  VCC    |  +3V3                                    |
|   3   |  EN     |  RST / TFT_RST (Reset / LCD)             |
|   4   |  GPIO36 |  SENSOR_VP / TP_IRQ (Touchscreen)        |
|   5   |  GPIO39 |  SENSOR_VN / TP_OUT (Touchscreen)        |
|   6   |  GPIO34 |  ADC                                     |
|   7   |  GPIO35 |  Header P3 Pin 3                         |
|   8   |  GPIO32 |  TP_DIN (Touchscreen)                    |
|   9   |  GPIO33 |  TP_CS (Touchscreen)                     |
|   10  |  GPIO25 |  TP_CLK (Touchscreen)                    |
|   11  |  GPIO26 |  AUDIO IN-                               |
|   12  |  GPIO27 |  Header CN1 Pin 2                        |
|   13  |  GPIO14 |  TFT_SCK (TFT)                           |
|   14  |  GPIO12 |  TFT_SDO (TFT)                           |
|   15  |  GND    |  Ground                                  |
|   16  |  GPIO13 |  TFT_SDI (TFT)                           |
|   17  | SHD/SD2 |  HOLD (SPI Flash)                        |
|   18  | SWP/SD3 |  WP (SPI Flash)                          |
|   19  | SCS/CMD |  CS (SPI Flash)                          |
|   20  | SCK/CLK |  SCK (SPI Flash)                         |
|   21  | SDO/SD0 |  SO (SPI Flash)                          |
|   22  | SDI/SD1 |  SI (SPI Flash)                          |
|   23  |  GPIO15 |  TFT_CS (TFT)                            |
|   24  |  GPIO02 |  TFT_RS (TFT)                            |
|   25  |  GPIO0  |  BOOT_SW                                 |
|   26  |  GPIO04 |  LED_RGB                                 |
|   27  |  GPIO16 |  LED_RGB                                 |
|   28  |  GPIO17 |  LED_RGB                                 |
|   29  |  GPIO05 |  TF_CS (SD Card)                         |
|   30  |  GPIO18 |  TF_CLK (SD Card)                        |
|   31  |  GPIO19 |  MCU_MISO (SD Card)                      |
|   32  |  NC     |  NA                                      |
|   33  |  GPIO21 |  TFT / Header P3 Pin 1                   |
|   34  |  RXD0   |  RXD2 Header P1 Pin 3                    |
|   35  |  TXD0   |  TXD2 Header P1 Pin 2                    |
|   36  |  GPIO22 |  Header P3 Pin 2                         |
|   37  |  GPIO23 |  MCU_MOSI (SD Card)                      |
|   38  |  GND    |  Ground                                  |
|   39  |  GND    |  Ground                                  |

### Links
[Schematic_LCM](https://github.com/luc-github/ESP3D-TFT/blob/main/references/2.8inch_ESP32-2432S028R/5-Schematic/ESP32-2432S028-LCM.jpg)

[Schematic_MCU](https://github.com/luc-github/ESP3D-TFT/blob/main/references/2.8inch_ESP32-2432S028R/5-Schematic/ESP32-2432S028-MCU.jpg)

[Aliexpress](https://www.aliexpress.com/item/3256804315935867.html)

***

