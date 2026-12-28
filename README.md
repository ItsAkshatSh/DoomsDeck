<h1 align="center">
  <br>
  <img src="https://raw.githubusercontent.com/ItsAkshatSh/DoomsDeck/refs/heads/main/assets/Dooms.png" width=90%>
  <br>
  <br>
  Doom's Deck
  <br>
</h1>
<div align="center">

![EasyEDA](https://img.shields.io/badge/Made%20with-EasyEDA-07162A)

DoomDeck is a small handheld PCB deck built around a Raspberry Pi Pico W, with a 0.96" OLED screen and a 3x3 matrix of tactile switches. It runs off a 3.7V 1200 mAh LiPo battery and charges over USB-C! The nine keys and the OLED make it a compact little terminal you can program however you like.
</div>

### Why?
I wanted to design a simple, fully custom cyberdeck of my own, with its own power and charging circuit instead of just wiring up dev boards.

## Parts!
- ***Raspberry Pi Pico W***, the brain of the deck, with built-in Wi-Fi!
- ***0.96" SSD1306 OLED***, a tiny I2C screen for the display
- ***3x3 tactile switch matrix***, nine keys wired with diodes to just six GPIO pins
- ***TP4056 charger*** with a ***USB-C connector***, for charging the LiPo battery
- ***3.7V 1200 mAh LiPo battery***, with a JST-PH connector so the deck is portable!

<div align='center'>

## Schematic
<div align="Center">
<img width="60%" height="60%" alt="image" src="https://github.com/ItsAkshatSh/DoomsDeck/blob/main/assets/SCH-IMG.png?raw=true" />
</div>

## PCB
<div align="Center">
<img width="60%" height="60%" alt="image" src="https://github.com/ItsAkshatSh/DoomDeck/blob/main/assets/pcb-top-yes.png?raw=true" />
</div>
<div align="Center">
<img width="60%" height="60%" alt="image" src="https://github.com/ItsAkshatSh/DoomDeck/blob/main/assets/pcb-silkscreen.png?raw=true" />
</div>

</div>



<div align='center'>

## BOM
|   S. No | Part                                    | Qty.      | Price           |
|--------:|:----------------------------------------|:----------|:----------------|
|       1 | Raspberry Pi Pico W                     | 1 Piece   | $11.00          |
|       2 | 0.96" OLED Display (SSD1306, I2C)       | 1 Piece   | $8.00           |
|       3 | 3.7V 1200mAh LiPo Battery (JST-PH)      | 1 Piece   | $18.95          |
|       4 | USB-C Connector (TYPE-C-31-M-12)        | 5 Pieces  | Incl. in PCB    |
|       5 | TP4056 LiPo Charger                     | 5 Pieces  | Incl. in PCB    |
|       6 | JST-PH 2-Pin Battery Connector          | 5 Pieces  | Incl. in PCB    |
|       7 | Tactile Switch (TS-1187A-B-A-B)         | 45 Pieces | Incl. in PCB    |
|       8 | PCB (from JLCPCB) + Shipping            | 5 Pieces  | $43.73          |
|         | Total                                   |           | $81.68          |


### Thank you HackClub!
