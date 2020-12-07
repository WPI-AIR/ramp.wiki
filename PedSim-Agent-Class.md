# PedSim Agent Class

Useful parameters:

**AgentType** (ped_agent.h)
* 0 - Adult - <Vmax = 0.9> <forceFactor= 0.5>
* 1 - Child - <Vmax = 0.9> <forceFactor= 0.5>
* 2 - Robot - <Vmax = 0.9> <forceFactor= 0.5>
* 3 - Elder - <Vmax = 0.9> <forceFactor= 0.5>

**Social Robot parameters** (agent.h)
```Ped::Tagent::setForceFactorSocial(CONFIG.forceSocial * 0.7);
Ped::Tagent::setForceFactorObstacle(35);
Ped::Tagent::setForceFactorDesired(4.2);
Ped::Tagent::setVmax(1.6);
Ped::Tagent::SetRadius(0.4);
```