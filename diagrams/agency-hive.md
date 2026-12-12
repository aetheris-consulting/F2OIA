# Federal agency hive — architectural reconstruction

This Mermaid rendering is an editorial reconstruction of the December 4 concept, not the original PNG artwork. It shows logical relationships, not a mandated physical topology.

```mermaid
flowchart TB
 subgraph Agency["Federal agency — single governance boundary"]
 H["Human institutional authority"] --> S["Agency Brain: strategy and synthesis"]
 H --> F["Federation and governance fabric"]
 S <--> F
 P["Portfolio / program / project brains"] <--> F
 F <--> C["Cloud Brain"]
 F <--> D["Data Brain"]
 F <--> Y["Cybersecurity Brain"]
 F <--> M["Finance / HR / Mission Brains"]
 C --> A["Scoped actors"]
 D --> B["Scoped actors"]
 Y --> E["Scoped actors"]
 O["Independent observation and assurance"] -.-> F
 end
 W["Workflow Knowledge Commons: reference templates only"] -. "approved import" .-> F
```

The fabric is a logical service boundary, not a super-brain with unrestricted access. External reference templates are not runtime federation.
