# RFID-EasyEda-PCB
This project is a 13.56 MHz NFC antenna circuit that generates a high-frequency signal using an oscillator and transmits it through a PCB coil. The coil creates an electromagnetic field, similar to those used in contactless systems like NFC cards and access control.

It demonstrates the basics of wireless energy transfer and RF communication, with an LED indicating that the circuit is active.

# Steps Taken

1. Create the schematic
Add the oscillator, antenna (coil footprint), LED with resistor, and capacitor.

2. Convert to PCB
Transfer the schematic to PCB layout.

3. Arrange components
Place the antenna on one side and keep the oscillator close to it.

4. Route connections
Connect all airwires using tracks.
⚠️ Do not draw any tracks inside the antenna coil.

5. Check antenna connections
Ensure only two connections from the coil (LA & LB).

6. Run DRC and fix issues
Ignore clearance errors related to the antenna footprint.

# Component List


**Component-----------------------Quantity--------------Description**

   13.56 MHz Oscillator IC-------------1---------------Generates RF signal

   NFC Antenna (25x48 mm PCB coil)-----1---------------Built-in PCB antenna

   Resistor (47Ω)----------------------1---------------Limits current for LED

   LED---------------------------------1---------------Indicator light

   Capacitor (220 nF)------------------1---------------Power stabilization

   Power Source (3.3V / 5V)------------1---------------Supplies power

# Images

<img width="990" height="635" alt="image" src="https://github.com/user-attachments/assets/4e41c14c-f8b1-4083-8f01-35d8ed746bd5" />
<img width="590" height="598" alt="image" src="https://github.com/user-attachments/assets/52919149-0089-4f91-aa6c-20a0f159a620" /> <img width="583" height="434" alt="image" src="https://github.com/user-attachments/assets/bfe348ed-4222-4f1f-be9e-b5a16fb2f14a" />






