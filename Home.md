
|||
|--|--|
|![](.imgs/robotWithArgo.png)|ARGO is a customized Jason architecture for programming embedded robotic agents using the Javino middleware. Jason is a well known agent-oriented programming language that relies on the Belief-Desire-Intention model and implements an AgentSpeak interpreter in Java. Javino is a middleware that enables automated design of embedded agents using Jason and it is aimed to be used in the robotics domain. |
|__Internal Actions__|__Description__|
.argo.port(___P___)|defines which serial port should be used by the agent, where ___P___ is a literal representing the port identification(e.g., COM8, ttyUSB0).
.argo.limit(___M___)| defines the sensing interval, where ___M___ is a value in milliseconds.
.argo.percepts(___open___\|___close___)|decides whether or not to perceive the exogenous environment (physical world).
.argo.act(___A___)| sends to the hardware an action, represented by literal ___A___, to be executed by a microcontroller;|
## ARGO _Hello World_
- [Blink Project with Jason](Argo-Hello-World-with-Jason)
- [Blink Project with JaCaMo](Argo-Hello-World-with-JaCaMo)

## ARGO Publications
|Year|Title|
|:--:|--|
|2024|[Dealing with the Unpredictability of Physical Resources in Real-World Multi-agent Systems](https://www.researchgate.net/publication/378961821_Dealing_with_the_Unpredictability_of_Physical_Resources_in_Real-World_Multi-agent_Systems)|
|2023|[Swapping Physical Resources at Runtime in Embedded MultiAgent Systems](https://www.researchgate.net/publication/372280650_Swapping_Physical_Resources_at_Runtime_in_Embedded_MultiAgent_Systems)|
|2016|[ARGO: An Extended Jason Architecture that Facilitates Embedded Robotic Agents Programming](https://www.researchgate.net/publication/311692258_ARGO_An_Extended_Jason_Architecture_that_Facilitates_Embedded_Robotic_Agents_Programming)|
|2016|[ARGO: A Customized Jason Architecture for Programming Embedded Robotic Agents](https://www.researchgate.net/publication/303009760_ARGO_A_Customized_Jason_Architecture_for_Programming_Embedded_Robotic_Agents)|

