Valtion hallinnon määrittelemät tutkintotavoitteet
* Korkeakoululainsäädäntö*
* Opetus- ja kulttuuriministeriön ohjaus
* laadunvarmistusjärjestelmät 

```mermaid
flowchart TD
    stop@{ shape: dbl-circ, label: "Stop" }
    start@{ shape: circ, label: "Start" }

    tuki_ala@{ shape: trap-b, label: "Tukitoiminnot Hallinto, kirjanpito yms" }
    tuki_ylä@{ shape: trap-t, label: "Tukitoiminnot eOppimispalvelut " }
    A("Line 1<br>Line 2") --> B["Another\nNode"]
    decision@{ shape: diamond, label: "Decision" }
    subgraph prosessit
    direction RL
    tuki_ala---stop
    end
```
```mermaid
flowchart LR
  subgraph TOP
    direction TB
    subgraph B1
        direction RL
        i1 -->f1
    end
    subgraph B2
        direction BT
        i2 -->f2
    end
  end
  A --> TOP --> B
  B1 --> B2
```
Limitation
If any of a subgraph's nodes are linked to the outside, subgraph direction will be ignored. Instead the subgraph will inherit the direction of the parent graph: