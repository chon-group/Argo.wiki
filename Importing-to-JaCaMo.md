## Tutorial: How to import the Hermes BDI-agent Architecture in a JaCaMo-CLI project 

[How to install the JaCaMo-CLI ?](https://github.com/chon-group/dpkg-jacamo)

#### Importing the Hermes:
1) In a terminal command, create a Multiagent System Project, using the command below:
```
jacamo app create multiAgentSystem
```

2) Including the maven dependencies repository:
```
sed -i '/repositories {/ a    maven { url "https://bitbucket.org/endler/contextnet-dependencies/raw/master/" }' multiAgentSystem/build.gradle
```

3) Change the file __multiAgentSystem/multiAgentSystem.jcm__, including the content below: 
```
mas multiAgentSystem {

    agent bob: sample_agent.asl {
      ag-arch: jason.Hermes 
    }

    uses package: hermes "com.github.chon-group:Hermes:+"
}
```

4) Change the file __multiAgentSystem/src/agt/sample_agent.asl__, including the content below:


```
// Agent bob in project multiAgentSystem

/* Initial beliefs and rules */
iotGateway("skynet.chon.group",5500).
myUUID("b91ea9e3-56e7-4547-b78d-3ba89cd9f949").

/* Initial goals */
!start.

/* Plans */
+!start: iotGateway(Server,Port) & myUUID(ID) <- 
  .hermes.configureContextNetConnection("skyNET", Server, Port, ID);
  .hermes.connect("skyNET").
```

5) Execute the Multiagent System
```
jacamo multiAgentSystem/multiAgentSystem.jcm
```
#### The expected output:

![](.imgs/jacamoImporting.png)

