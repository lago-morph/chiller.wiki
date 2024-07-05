# Chiller API unit test
```mermaid
    C4Deployment
    title Deployment diagram for development environment

    

    Deployment_Node(comp, "Developer's computer", "Microsoft Windows or Apple macOS"){
        Deployment_Node(vmware, "VMWare Workstation", "VMWare") {
           Deployment_Node(ubuntu, "Ubuntu 22.04 LTS"){
              Deployment_Node(shell1, "Shell", "bash") {
                 Deployment_Node(python3, "Python3 interpreter") {
                    Component(pytest, "Test runner", "pytest")
                    Component(capi_unit, "test directory", "python", "unit test cases")
                    Component(chiller_api, "Chiller API", "python", "code under test")
                 }
              }
              Deployment_Node(docker, "Docker"){
                 Container(pgcontainer, "Chiller DB", "Docker container", "PostgreSQL")
              }
              ContainerDb(pgfile, "Postgres files", "local filesystem", "Mount in docker container")
           }
        }
   }
   Rel(pgcontainer, pgfile, "Reads from and writes to", "Docker volume")
   Rel(pytest, capi_unit, "find test cases")
   Rel(capi_unit, chiller_api, "directly call functions")
   Rel(chiller_api, pgcontainer, "SQL", "TCP 5432")
   UpdateRelStyle(pgcontainer, pgfile, $offsetY="-40", $offsetX="5")

UpdateLayoutConfig($c4ShapeInRow="5", $c4BoundaryInRow="3")
```
# Chiller API integration test
```mermaid
    C4Deployment
    title Deployment diagram Chiller API integration test

    Deployment_Node(comp, "Developer's computer", "Microsoft Windows or Apple macOS"){
        Deployment_Node(vmware, "VMWare Workstation", "VMWare") {
           Deployment_Node(ubuntu, "Ubuntu 22.04 LTS"){
              Deployment_Node(shell2, "Shell 2", "bash") {
                 Deployment_Node(python3, "Python3 interpreter") {
                    Component(pytest, "Test runner", "pytest")
                    Component(csdk_int, "integration_test directory", "python", "integration test cases")
                    Component(chiller_sdk, "Chiller SDK", "python", "generated code")
                 }
              }
              Deployment_Node(shell1, "Shell 1", "bash") {
                 Deployment_Node(flask1, "Development server", "Flask") {
                    Component(chiller_api, "Chiller API", "python", "code under test")
                 }
              }
              Deployment_Node(docker, "Docker"){
                 Container(pgcontainer, "Chiller DB", "Docker container", "PostgreSQL")
              }
              ContainerDb(pgfile, "Postgres files", "local filesystem", "Mount in docker container")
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