# Chiller API unit test
```mermaid
flowchart LR
  classDef containerClass fill:#bfb
  classDef dbClass fill:#8df
  classDef userClass fill:#fcc
  classDef ingressClass fill:#ffa
  subgraph devpc["Developer PC"]
    subgraph vmware["VMWare Workstation Pro"]
      subgraph ubuntu["Ubuntu 24.04 LTS"]
        direction LR
        db[("`Postgres files
              Docker volume mount`")]:::dbClass
        subgraph docker["Docker"]
          pgcontainer["`PostgreSQL 
                        container`"]:::containerClass
        end
        subgraph shell1["Shell"]
          subgraph python["pytest"]
              pytest["runner"] -- find tests --> capi_unit["`test directory
                                                                            unit test cases`"] -- call --> chiller_api["`Chiller API 
                                                                                                                                  code under test`"]
          end
        end
      end
    end
  end
  class ubuntu userClass
  pgcontainer -- read/write --> db
  chiller_api -- SQL port 5432 --> pgcontainer
```



# Chiller API integration test
```mermaid
flowchart LR
  classDef containerClass fill:#bfb
  classDef dbClass fill:#8df
  classDef userClass fill:#fcc
  classDef ingressClass fill:#ffa
  subgraph devpc["Developer PC"]
    subgraph vmware["VMWare Workstation Pro"]
      subgraph ubuntu["Ubuntu 24.04 LTS"]
        direction LR
        db[("`Postgres files
              Docker volume mount`")]:::dbClass
        subgraph docker["Docker"]
          pgcontainer["`PostgreSQL 
                        container`"]:::containerClass
        end
        subgraph shell1["Shell 1"]
          subgraph python1["pytest"]
              pytest["runner"] -- find test cases --> capi_unit["`integration_test directory
                                                                               test cases`"] -- directly call --> chiller_sdk["`Chiller SDK 
                                                                                                                                  generated code`"]
          end
        end
        subgraph shell2["Shell 2"]
          subgraph flask["flask dev server"]
              chiller_api["`chiller_api 
                     code under test`"]
          end
        end
      end
    end
  end
  class ubuntu userClass
  pgcontainer -- read/write --> db
  chiller_sdk -- HTTP -->  flask
  chiller_api -- SQL port 5432 --> pgcontainer
```


```mermaid
    C4Deployment
    title Deployment diagram Chiller API integration test

    Deployment_Node(comp, "Developer's computer", "Microsoft Windows or Apple macOS"){
        Deployment_Node(vmware, "VMWare Workstation", "VMWare") {
           Deployment_Node(ubuntu, "Ubuntu 24.04 LTS"){
              Deployment_Node(shell1, "Shell 1", "bash") {
                 Deployment_Node(flask1, "Development server", "Flask") {
                    Component(chiller_api, "Chiller API", "python", "code under test")
                 }
              }
              Deployment_Node(docker, "Docker"){
                 Container(pgcontainer, "chiller-postgres", "Docker container", "postgres:16.3-alpine")
              }
              ContainerDb(pgfile, "Postgres volume mount", "filesystem", "/tmp/pgfile")
              Deployment_Node(shell2, "Shell 2", "bash") {
                 Deployment_Node(python3, "Python3 interpreter", "pytest") {
                    Component(pytest, "pytest test runner", "python")
                    Component(csdk_int, "integration_test directory", "python", "integration test cases")
                    Component(chiller_sdk, "Chiller SDK", "python", "generated code")
                 }
              }
           }
        }
   }
   Rel(pytest, csdk_int, "find test cases")
   Rel(csdk_int, chiller_sdk, "directly call functions")

   Rel(pgcontainer, pgfile, "Reads from and writes to", "Docker volume")
   Rel(chiller_sdk, chiller_api, "API Call", "HTTP")
   Rel(chiller_api, pgcontainer, "SQL", "TCP 5432")
   UpdateRelStyle(pgcontainer, pgfile, $offsetY="-40", $offsetX="5")


```