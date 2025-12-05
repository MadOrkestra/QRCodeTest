# QR Code Display on TFT_eSPI

This project demonstrates how to generate and display QR codes on a TFT display using the TFT_eSPI library. The QR code is rendered to a sprite (off-screen buffer) first, allowing for flexible positioning and manipulation before displaying it on the screen.

## Features

- Renders QR codes to a sprite buffer for flexible positioning
- Automatically scales QR code to fit the sprite size
- Centers QR code on the display (configurable)
- Supports custom QR code sizes and positions

## Requirements

### Hardware
- ESP32 or compatible microcontroller
- TFT display compatible with TFT_eSPI library
- SPI connection between microcontroller and display

### Software Libraries

Install the following Arduino libraries:

1. **QRcodeDisplay** - Base QR code library
   - GitHub: https://github.com/yoprogramo/QRcodeDisplay
   - Install via: Arduino Library Manager or manual installation

2. **QRcode_eSPI** - TFT_eSPI adapter for QR codes
   - GitHub: https://github.com/yoprogramo/QRcode_eSPI
   - Install via: Arduino Library Manager or manual installation

3. **TFT_eSPI** - TFT display library
   - GitHub: https://github.com/Bodmer/TFT_eSPI
   - **Important**: Make sure to configure TFT_eSPI for your specific display
   - Do not overwrite your TFT_eSPI setup when installing other libraries

## Configuration

### QR Code Size
Modify the `qrSize` variable in `setup()` to change the QR code dimensions:
```cpp
int qrSize = 200;  // Change this value (in pixels)
```

### QR Code Position
Adjust `spriteX` and `spriteY` to position the QR code anywhere on the display:
```cpp
int spriteX = (display.width() - qrSize) / 2;   // X position
int spriteY = (display.height() - qrSize) / 2;  // Y position
```

### QR Code Content
Change the string passed to `qrcode.create()` to encode different data:
```cpp
qrcode.create("https://cardanothings.io");  // Your URL or text here
```

### Display Settings
Modify display initialization settings as needed:
```cpp
display.invertDisplay(true);  // Invert colors (set to false if not needed)
display.setRotation(0);       // 0-3 for different orientations
display.fillScreen(TFT_BLACK); // Background color
```

## How It Works

1. **Sprite Creation**: A sprite (off-screen buffer) is created with the desired QR code size
2. **QR Code Generation**: The QR code library calculates the optimal scaling factor and renders the QR code to the sprite
3. **Positioning**: The sprite position is calculated to center it on the display (or at custom coordinates)
4. **Display**: The sprite is pushed to the display at the specified position

## Notes

- The QR code includes a mandatory "quiet zone" (4-module margin) as required by the QR code standard
- The actual rendered QR code size may be slightly less than the sprite size due to integer division in scaling calculations
- Sprites use RAM, so larger sprites require more memory
- The QR code is static and doesn't update in the loop

## Troubleshooting

- **Display not showing**: Check TFT_eSPI configuration and wiring
- **QR code too small/large**: Adjust the `qrSize` variable
- **Memory issues**: Reduce `qrSize` if you get out-of-memory errors
- **QR code not scannable**: Ensure the quiet zone is preserved and the code isn't too small

## License

Check the individual library licenses for usage terms.

