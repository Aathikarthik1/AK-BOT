# AK-Bot

<p align="center">
  <img width="371" height="332" alt="image" src="https://github.com/user-attachments/assets/b52e9286-a1b0-4290-88cc-9fac2471f54f" />
</p>

AK-Bot is a mini music player for my desk. It uses ESP32 microcontroller to read and play the music files stored on a microSD card. It has a built-in speaker, an OLED Display, and physical buttons for music playback.

---

## Features

- Plays audio files stored on an SD card.
- Displays song name, author, and maybe after finishing, I might add the cover for fun.
- Able to play, pause, and go to previous or next song.
- It has a built-in speaker.

## How it Works

The ESP32 Feather V2 is the main controller of the device. It reads music files from the microSD card, and receives button inputs to control playback. The audio data is then sent to the MAX98357A amplifier, which provides audio signals for Speaker. While, the ESP32 updates the OLED display information such as Song Name, Autho Name, and Song Cover (maybe). The entire product is powered using a rechargeable Lipo battery. All components are inside a custom 3D-Printer container.

## Why I Made it

I wanted to learn electronics, and be consistent toward this project. I am really interested in music, and always wanted a simple display that plays my favorite songs. So, I decided to create AK-Bot.

## Hardware

- Esp32 Feather V2
- 2.42" OLED Display
- MAX98357A
- 3" Speaker
- Lipo Battery
- SD Card breakout
- Tactile Buttons

---

## BOM List

| Item | Qty | Supplier | Cost/item | Total Cost |
| :--- | :---: | :--- | :---: | :---: |
| [ESP32 Feather V2](https://www.adafruit.com/product/5400) | 1 | Adafruit | $19.95 | $19.95 |
| [2.42" Hosyond OLED Display Module](https://a.co/d/0aHXb0Xj) | 1 | Amazon | $15.99 | $15.99 |
| [MAX98357A](https://www.adafruit.com/product/3006) | 1 | Adafruit | $5.95 | $5.95 |
| [3" Speaker](https://www.adafruit.com/product/1314) | 1 | Adafruit | $1.95 | $1.95 |
| [3.7V 1000mAh Lipo Battery](https://www.amazon.com/dp/B07BTWK13N) | 1 | Amazon | $8.69 | $8.69 |
| [SD Card Breakout Board](https://www.adafruit.com/product/4682) | 1 | Adafruit | $3.50 | $3.50 |
| [Tactile Buttons 6mm](https://www.adafruit.com/product/367) | 1 | Adafruit | $2.50 | $2.50 |
| Estimated total shipping | 1 | — | — | $11.3 |
| **Total** | | | | **$69.83** |

Alright, other than those items, We also need SDCard, and Wires. I have some wires from my previos project. I am going to be using that. And I also have SDCards.

In terms of 3D prinintg, it is apprxoimately 10 dollars. I am able to cover for 3d-prining. And taxes and shipping is also around 12 dollars. I am also covering for that.

For testing phase, it requires jumper wires and breadboard to check everything works. And I alrady have those so I am not adding it to my BOM List.

For Adafruit, the total shipping and tax cost will be 9.51. And for amazon, since I have Free shipping, the tax is 1.79. 

So After all that, here is the TOTAL cost for the project. 

| Expense | Cost |
| :--- | :---: |
| Electronics and Components | $58.53 |
| Shipping and Taxes | $11.30 |
| 3D Printing | ~$10.00 |
| **Total Estimated Cost** | **$79.83** |


---

## CAD Pictures (ONSHAPE)

| Front | Side | Back |
| :---: | :---: | :---: |
| <img width="350" height="304" alt="image" src="https://github.com/user-attachments/assets/e6cb51cb-9d7a-4120-9116-36d07b8c271c" />
 | <img width="398" height="384" alt="Side" src="https://github.com/user-attachments/assets/bb1988f6-c5e9-48c4-aa57-29a6615eb2bc" /> | <img width="367" height="386" alt="Back" src="https://github.com/user-attachments/assets/886e2376-0cc0-4e8a-8c02-0121e9ad6d88" /> |

| Bottom | Top |
| :---: | :---: |
| <img width="265" height="192" alt="Bottom" src="https://github.com/user-attachments/assets/134c3505-edf8-40c7-893a-9f2c645ad99f" /> | <img width="335" height="291" alt="Top" src="https://github.com/user-attachments/assets/d75ff8d3-6c43-42f7-967d-3dd044bdf1b6" /> |


[Onshape Project Link](https://cad.onshape.com/documents/bfda91b5d3e340cd90761920/w/302cf6c8128d2af969420f96/e/d34874ec255705a0049a8c8c?renderMode=0&uiState=6b14962246ced39629252e38)
