<h1>Instructions:</h1>
This guide describes the steps required to solder and assemble HestiaPi Touch from parts.

We offer all difficult parts as <strong><a href="https://hestiapi.com/product/preorder-hestiapi-touch-kit-saver/">HestiaPi Kit</a></strong> to save you from sourcing all separately.

Assembly with the case and wall is not covered here.
<h1>Components:</h1>
See <a href="https://hestiapi.com/downloads/">BOM</a> for details.

0. RaspberryPi Zero or RaspberryPi Zero W

1. PCB with all SMD parts presoldered (not shown here)

<a href="https://hestiapi.com/wp-content/uploads/IMG_3568.jpg"><img class="aligncenter wp-image-1267 size-medium" src="https://hestiapi.com/wp-content/uploads/IMG_3568-300x225.jpg" alt="" width="300" height="225"></a>

2. Touchscreen LCD with protective film to be removed only at the very end

<a href="https://hestiapi.com/wp-content/uploads/IMG_3569.jpg"><img class="aligncenter wp-image-1269 size-medium" src="https://hestiapi.com/wp-content/uploads/IMG_3569-300x225.jpg" alt="" width="300" height="225"></a>

3. 5V relays (2pcs)

<a href="https://hestiapi.com/wp-content/uploads/IMG_3571.jpg"><img class="aligncenter wp-image-1270 size-medium" src="https://hestiapi.com/wp-content/uploads/IMG_3571-300x225.jpg" alt="" width="300" height="225"></a>

4. 5V Power supply

<a href="https://hestiapi.com/wp-content/uploads/IMG_3572.jpg"><img class="aligncenter wp-image-1271 size-medium" src="https://hestiapi.com/wp-content/uploads/IMG_3572-300x225.jpg" alt="" width="300" height="225"></a>

5. 1x4 terminal block

<a href="https://hestiapi.com/wp-content/uploads/IMG_3574.jpg"><img class="aligncenter wp-image-1272 size-medium" src="https://hestiapi.com/wp-content/uploads/IMG_3574-300x225.jpg" alt="" width="300" height="225"></a>

6. BME280 sensor

<a href="https://hestiapi.com/wp-content/uploads/IMG_3576.jpg"><img class="aligncenter wp-image-1274 size-medium" src="https://hestiapi.com/wp-content/uploads/IMG_3576-300x225.jpg" alt="" width="300" height="225"></a>

7. 1x4 Female pin headers (2pcs) and 1x4 male-to-male dupont cable

<a href="https://hestiapi.com/wp-content/uploads/IMG_3577.jpg"><img class="aligncenter wp-image-1275 size-medium" src="https://hestiapi.com/wp-content/uploads/IMG_3577-300x225.jpg" alt="" width="300" height="225"></a>

8. Reset button

<a href="https://hestiapi.com/wp-content/uploads/IMG_3578.jpg"><img class="aligncenter wp-image-1276 size-medium" src="https://hestiapi.com/wp-content/uploads/IMG_3578-300x225.jpg" alt="" width="300" height="225"></a>

9. 2x18 male pin header

<a href="https://hestiapi.com/wp-content/uploads/IMG_3579.jpg"><img class="aligncenter wp-image-1277 size-medium" src="https://hestiapi.com/wp-content/uploads/IMG_3579-300x225.jpg" alt="" width="300" height="225"></a>

10. MicroSD card

<a href="https://hestiapi.com/wp-content/uploads/IMG_3580.jpg"><img class="aligncenter wp-image-1278 size-medium" src="https://hestiapi.com/wp-content/uploads/IMG_3580-300x225.jpg" alt="" width="300" height="225"></a>

11. USB WiFi adapter with microUSB converter (unless RaspberryPi Zero W is used)

<a href="https://hestiapi.com/wp-content/uploads/IMG_3575.jpg"><img class="aligncenter wp-image-1273 size-medium" src="https://hestiapi.com/wp-content/uploads/IMG_3575-300x225.jpg" alt="" width="300" height="225"></a>

12. Screws and nuts for fixing PCB to case and screws for fixing case to wall

<a href="https://hestiapi.com/wp-content/uploads/IMG_3581.jpg"><img class="aligncenter wp-image-1279 size-medium" src="https://hestiapi.com/wp-content/uploads/IMG_3581-300x225.jpg" alt="" width="300" height="225"></a>

<h1>Tools needed:</h1>
<ol>
 	<li>Your favourite soldering tools</li>
 	<li>3mm drill bit</li>
 	<li>Pliers</li>
 	<li>Wire cutter</li>
</ol>
<h1>Mechanical preparation:</h1>
In order to save space, the black <span data-dobid="hdw">protruding</span> camera connector's plastic lock needs to be removed by force. Pull by hand one side first, then the other one and remove.

<a href="https://hestiapi.com/wp-content/uploads/IMG_3584.jpg"><img class="aligncenter wp-image-1280 size-medium" src="https://hestiapi.com/wp-content/uploads/IMG_3584-300x225.jpg" alt="" width="300" height="225"></a>

<a href="https://hestiapi.com/wp-content/uploads/IMG_3585.jpg"><img class="aligncenter wp-image-1281 size-medium" src="https://hestiapi.com/wp-content/uploads/IMG_3585-300x225.jpg" alt="" width="300" height="225"></a>

For easier assembly with the case by the supplied screws and nuts a 3mm drill is advised to be used for clearance on the 4 holes on the RaspberryPi.

<a href="https://hestiapi.com/wp-content/uploads/IMG_3592.jpg"><img class="aligncenter wp-image-1283 size-medium" src="https://hestiapi.com/wp-content/uploads/IMG_3592-300x225.jpg" alt="" width="300" height="225"></a>
<h1>Soldering order:</h1>
<ol>
 	<li>If your RaspberryPi came with headers presoldered you will need to remove the last 4 (2 and 2) from the right hand side as shown above. Add some solder at the bottom and gently push in. You don't need to completely remove the pin. Just make sure it does not protrude and lays flat on the HestiaPi PCB.</li>
 	<li>Solder the reset button in the RUN pins on RaspberryPi with the button facing the GPIO pins, up. It may touch the two GPIO pins but this will not affect anything. It has a 2.5mm spacing while the RUN pins 2.54mm so it may be a bit tight. Be careful not to bend the legs.
 	
<a href="https://hestiapi.com/wp-content/uploads/IMG_3590.jpg"><img class="aligncenter wp-image-1282 size-medium" src="https://hestiapi.com/wp-content/uploads/IMG_3590-300x226.jpg" alt="" width="300" height="226"></a></li>
 	
<li>Solder the male 2x18 pin header starting from RaspberryPi's pin 1, on the left, leaving 4-pin space, on the right, for the reset button to be pressed. Take extra care and the right soldering temperature in order to leave the least solder on the pins. The pins at the bottom will need to enter through the PCB too so if too much solder is used, they will not fit.
 	
<a href="https://hestiapi.com/wp-content/uploads/IMG_3593-1.jpg"><img class="aligncenter wp-image-1296 size-medium" src="https://hestiapi.com/wp-content/uploads/IMG_3593-1-300x226.jpg" alt="" width="300" height="226"></a></li>
 	
<li>Align, starting from pin 1, the PCB and the RaspberryPi with the male header already soldered. Make sure the 4 fixing holes of the PCB align with the 4 fixing holes of the RaspberryPi. Keep them tightly pressed until you solder 4 pins on left end and 4 pins on the right. Then solder the rest.

<a href="https://hestiapi.com/wp-content/uploads/IMG_3592.jpg" rel="attachment wp-att-1283"><img class="aligncenter wp-image-1283 size-medium" src="https://hestiapi.com/wp-content/uploads/IMG_3592-300x225.jpg" alt="" width="300" height="225"></a>

<a href="https://hestiapi.com/wp-content/uploads/IMG_3596.jpg"><img class="aligncenter wp-image-1285 size-medium" src="https://hestiapi.com/wp-content/uploads/IMG_3596-300x226.jpg" alt="" width="300" height="226"></a>

<a href="https://hestiapi.com/wp-content/uploads/IMG_3597.jpg"><img class="aligncenter wp-image-1286 size-medium" src="https://hestiapi.com/wp-content/uploads/IMG_3597-300x225.jpg" alt="" width="300" height="225"></a></li>

<li>Solder the terminal block, the power supply and the relays, ideally in this order.</li>

<li>If you design your own case and space is plenty, solder the 2 female 1x4 headers on the PCB (labeled BME) and BME sensor. Otherwise bend and solder the dupont 1x4 wire directly to the PCB and BME sensor. VIN to +, GND to -, SCL to SCL and SDA to SDA. The Hex case has a tight sensor compartment at the bottom and some people have pulled the connectors apart by accident stopping temperature readings.

<a href="https://hestiapi.com/wp-content/uploads/IMG_3592-1.jpg" rel="attachment wp-att-1299"><img class="aligncenter wp-image-1299 size-medium" src="https://hestiapi.com/wp-content/uploads/IMG_3592-1-300x225.jpg" alt="" width="300" height="225"></a></li>

<li>Align the LCD to pin 1 and press gently all the way down. If you are using the Hex case, the LCD needs to be secured to the cover first. 

<a href="https://hestiapi.com/wp-content/uploads/IMG_3553.jpg" rel="attachment wp-att-1222"><img class="aligncenter wp-image-1222 size-medium" src="https://hestiapi.com/wp-content/uploads/IMG_3553-300x225.jpg" alt="" width="300" height="225"></a></li>

</ol>
<h1>Hints and tips</h1>
The LCD needs to be connected before powering HestiaPi as it initialises on boot only (otherwise it looks blank-white and touch events do not register) and it may also cause a freeze or reboot due to power spike.

If you cannot control mains, that is having it off during all the time of installation, our advise is to leave the SD card and LCD out, connect all 4 wires (Neutral to N, Line to L, Water to W and Heating to H), partly (not fully) insert the SD and finish off case installation with the LCD attached to the cover.

Once all is done, from outside of the case, push first the SD all the way in (it does not lock-click in place) and then insert a non-metallic tool and press the reset button. HestiaPi will boot and in about 10-15sec the LCD will show some of the boot messages.