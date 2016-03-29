## **core board:**

###top side:

- w/ SPI flash **OR** SPI RAM (depending on what it is you want to do), ADP150 regulator, codec, op amps:

![](https://c2.staticflickr.com/2/1686/25512060853_022a4afc43_b.jpg)

- **note the pad labelled `zero*` -- nothing needs to go there!**

- the op amp labelled `in` is the standard inverting configuration; it serves as an attenuator. as per BOM, `fb` should be 27k.

- the op amp labelled "out" is the standard non-inverting configuration; it serves an an amplifier. as per BOM, `fb` should be 27k, `gnd` 5k6.

- the divider (= input bias voltage) should be formed by 47k and 30k, as shown in the picture. (not 10k/10k (as on the silkscreen))

###bottom side: 

- w/ teensy (not shown), SD card socket (not shown), LM1117-5:

![](https://c2.staticflickr.com/2/1579/25841824800_7dccdba938_b.jpg)

## **control board:**

note (1): the tact switches used aren't quite tall enough. don't try to push them all the way through but leave some clearance (a few mm) in between the pcb and the body of the switch, as pictured below -- not too much clearance, of course, the switches shouldn't push against the panel.

note (2): the 1206 pads should really be 1uF, not 100n (as labelled on the silkscreen)

![](https://farm1.staticflickr.com/549/18890377856_aa5c40ea83_c.jpg)


if you don't insist on illuminated tact switches, you could use regular tact switches (6x6mm), too:

![](https://farm6.staticflickr.com/5498/18239812304_45771ef924_z.jpg)



