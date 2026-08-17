
<h1>Low Power Audio Amplifier</h1>

<h2>Description</h2>
I have designed and built a class AB audio amplifier in order to amplify a low-level signal coming from a laptop sound board. Bringing this project to life required thorough research into various analog circuits and discrete devices. Throughout this project I learnt to overcome huge technical, theoretical and practical problems and by doing that I significantly deepened my understanding regarding amplifier stages circuits and troubleshooting.
<br />

<h2>The Technology of the Circuit</h2>
I have attached below an image with the design made in Tina Spice simulator. The circuit has two main gain stages: The first one is the voltage amplifier consisting in an OpAmp wired in an inverting configuration with an input impedance of 30 kohms routed in series with a volume potentiometer. The OpAmp has a negative feedback loop ,a 3 Mohms resistor, which makes the gain of the OpAmp to be around -100 when the volume is at maximum. The second stage contains a vbe multiplier with a class AB output stage whose gain is almost unity. Its role is to amplify the current on the power transistors connected to the load. The amplifier is powered by a dual voltage source of +9V and -9V and the signal source is actually the laptop itself. 
<br />
<h2>The Schematic in Simulator</h2>
<img src="https://imgur.com/SR3YW1U.png="80% width="80%" alt="Disk Sanitization Steps"/>
<br />

<p align="center">
  Watch video:  (https://imgur.com/KCqMg5V)

 <br/>

