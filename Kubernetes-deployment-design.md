```mermaid
flowchart LR
  classDef serviceClass fill:#bfb
  classDef dbClass fill:#8df
  classDef userClass fill:#fcc
  classDef ingressClass fill:#ffa
  classDef podClass fill:#edf
  classDef secretClass fill:#fda
  classDef containerClass fill:#eee
  subgraph cluster
    direction LR
    subgraph frontend-deployment
      frontend-pod-1
      frontend-pod-n
    end
    subgraph api-deployment
      api-pod-1
      api-pod-n
    end
    subgraph db-pod
      db-container --- db-secret1[/db-secret/]
      db-container --> db-file[(DB-PVC)]:::dbClass
    end
    subgraph api-pod-1
      api-container --- db-secret2[/db-secret/]
    end
    subgraph api-pod-n
      api-container2[api-container] --- db-secret3[/db-secret/]
    end
    ingress:::ingressClass --> frontend-service:::serviceClass --> frontend-pod-1 & frontend-pod-n -->
    api-service:::serviceClass --> api-pod-1 & api-pod-n --> db-service:::serviceClass --> db-pod
  end
  class db-pod,api-pod-1,api-pod-n,frontend-pod-1,frontend-pod-n podClass
  class db-secret1,db-secret2,db-secret3 secretClass
  class db-container,api-container,api-container2 containerClass
  user((user)):::userClass --> ingress
```
