|[Examples](Examples)|[Tools](Tools)|[Wiki](Home)|
|--------------------|----------------------------|------------|

In this tutorial you will learn how to import the Argo BDI-agent Architecture in a JaCaMo project and execute a Blink Project (_hello world_). 

### Dependencies:
1. JaCaMo Framework already installed.
	
	[![](.imgs/jaCaMoFramework.png)](https://jason-lang.github.io/jason/jason-cli/readme.html)
	
	- [JaCaMo-CLI tutorial installation in Linux via _apt-get_ ](https://github.com/chon-group/dpkg-jacamo)
	- [JaCaMo-CLI tutorial other platforms](https://jacamo-lang.github.io/jacamo/install.html)

2. An IoT device using a serial communication channel, programmed using the Javino Blink Example.
	
	|Arduino|SimulIDE|
	|:-----:|:------:|
	|[![](.imgs/arduinoBoard.png)]((Blink-Tutorial-with-Arduino-Board))|[![](.imgs/arduinoSimulIDE.png)](Blink-Tutorial-with-SimulIDE)|
	| [Blink tutorial with Arduino Board](Blink-Tutorial-with-Arduino-Board) | [Blink tutorial with SimulIDE](Blink-Tutorial-with-SimulIDE) |

### Instructions:
1) In a terminal command, create a Multiagent System Project, using the command below:
	```
	jacamo app create jacamoWithArgo --console
	```

2) Include the Argo Package in the JaCaMo Project. Edit  the project file __jacamoWithArgo/jacamoWithArgo.jcm__  as follows:

	```
	mas jacamoWithArgo {
		agent bob: sample_agent.asl {
		ag-arch: jason.Argo
		}
		uses package: argo "com.github.chon-group:Argo:+"
	}
	```

3) Change the file __jacamoWithArgo/src/agt/sample_agent.asl__ including the content below:

	```
	/* Initial beliefs and rules */
	serialPort(ttyACM0).            /* physical Arduino Board in /dev/ttyACM0  */
	//serialPort(ttyUSB0).          /* physical Arduino Board in /dev/ttyUSB0  */
	//serialPort(ttyEmulatedPort0). /* simulated arduino with simulIDE         */

	/* Initial goals */
	!start.

	/* Plans */
	+!start:
	serialPort(Port) <- 
		.print("Ah, Mr. Anderson, I see you are as predictable in this world as you are in the other.");
		.argo.port(Port);
		.argo.percepts(open).

	+ledStatus(on) <-
		.print("Turning ON  the Led in Arduino!");
		.argo.act(ledOff).

	+ledStatus(off) <-
		.print("Turning OFF the Led in Arduino!");
		.argo.act(ledOn).

	+port(Port,Status):
	Status = off | Status = timeout <-
		.argo.percepts(close);
		.print("It's not over, Mr. Anderson! It's not over!").

	```

5) Execute the Multiagent System
	```
	jacamo jacamoWithArgo/jacamoWithArgo.mas2j
	```
### The expected output:

![](.imgs/jaCaMoBlinkSimulIDE.png)