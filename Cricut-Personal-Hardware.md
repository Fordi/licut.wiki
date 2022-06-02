# Cricut Personal Hardware

<aside style="float: right; width: 35%; padding-right: 20px; padding-bottom: 5px;">
  <figure>
    <img src="https://user-images.githubusercontent.com/116676/171526982-ba3d006b-5c28-4fb4-b822-10fcd2c23b8d.png" style="width: 180px" />
    <figcaption>Cricut Personal with a cartridge loaded (no keyboard mat placed)</figcaption>
  </figure>
  <figure>
    <img src="https://user-images.githubusercontent.com/116676/171527153-75c4e467-e73c-4b09-a3b1-653330ea0e86.png" style="width: 180px" />
    <figcaption>Cricut Personal with the main PCB exposed</figcaption>
  </figure>
</aside>

The Cricut Personal is a low end Cricut unit that accepts 6"x12" cutting mats. Here's an idea of what one of these devices has under the hood:

## Actuators:

* 2 Steppers – 42BYGH4418 – These are standard NEMA 17 sized steppers with 6 leads. I didn’t find any specific data on this stepper most likely driven in a unipolar configuration.
* 1 Solenoid – The cutter head seems to be a custom solenoid setup.

## Chips:

* [ATmega128](https://www.microchip.com/en-us/product/ATmega128) – Main microcontroller for the entire system.
    * 128 kbytes of FLASH Program Memory
    * 4 kbytes of EEPROM
    * 4 kbytes of SRAM
* [FT232BM](https://www.ftdichip.com/old2020/Products/ICs/FT232B.html) – FTDI USB to RS232 converter chip.
* [AT45DB041D](http://ww1.microchip.com/downloads/en/DeviceDoc/doc3443.pdf) – 4MBit Serial EEPROM – This seems to be where the built in “Goerge and Basic Shapes” cartridge data is stored.

## Power:

* [LM317](https://www.ti.com/lit/ds/symlink/lm317.pdf) – 1.5A adjustable voltage regulator – Outputs 2.4V at power on.
* [LM2576](https://www.ti.com/lit/ds/symlink/lm2576hv.pdf) – 5Volt 3A Step Down Switching Regulator
* 18V 2.5A Power Brick – Labeling seems to suggest there are 16V, 20V, and 21V versions as well.

## Other Parts:

* [BD243C](https://www.onsemi.com/pdf/datasheet/bd243b-d.pdf) NPN Transistors and high wattage resistors 
    – These 8 transistors are driving the individual stepper coils. The power resistors, transistors, and diodes in the center of the motherboard above all form the stepper control for the two steppers used in the setup. The steppers are driven off of the 18V supply from the power brick.

* Potentiometers – The speed, pressure, and size dials are all just connected directly to potentiometers.