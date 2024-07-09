```mermaid
flowchart LR
  classDef apiClass fill:#bfb
  classDef dbClass fill:#8df
  classDef userClass fill:#fcc
  classDef ingressClass fill:#ffa
  subgraph cluster
    direction LR
    ingress:::ingressClass --> frontend-service
    subgraph frontend
        direction TB
        frontend-service
    end
    subgraph backend
        direction BT
        api-service-user:::apiClass
        api-service-movies:::apiClass
    end
    subgraph database
      db[(DB)]:::dbClass
    end
    api-gateway
  end
  frontend-service --> api-gateway
  api-gateway --> api-service-user
  api-gateway --> api-service-movies
        api-service-user -.-> db 
        api-service-movies -.-> db

  user((user)):::userClass --> ingress
```
