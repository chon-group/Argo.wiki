|Action|Description|
|--|--|
.argo.port(___P___)|defines which serial port should be used by the agent, where ___P___ is a literal representing the port identification(e.g., COM8, ttyUSB0).
.argo.limit(___M___)| defines the sensing interval, where ___M___ is a value in milliseconds.
.argo.percepts(___open___\|___close___)|decides whether or not to perceive the exogenous environment (physical world).
.argo.act(___A___)| sends to the hardware an action, represented by literal ___A___, to be executed by a microcontroller;
