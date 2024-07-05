# Chiller API unit test
```mermaid
    C4Deployment
    title Deployment diagram for development environment

    

    Deployment_Node(comp, "Developer's computer", "Microsoft Windows or Apple macOS"){
        Deployment_Node(vmware, "VMWare Workstation", "VMWare") {
           Deployment_Node(ubuntu, "Ubuntu 24.04 LTS"){
              Deployment_Node(shell1, "Shell", "bash") {
                 Deployment_Node(python3, "Python3 interpreter", "pytest") {
                    Component(pytest, "pytest test runner", "python")
                    Component(capi_unit, "test directory", "python", "unit test cases")
                    Component(chiller_api, "Chiller API", "python", "code under test")
                 }
              }
              Deployment_Node(docker, "Docker"){
                 Container(pgcontainer, "chiller-postgres", "Docker container", "postgres:16.3-alpine")
              }
              ContainerDb(pgfile, "Postgres volume mount", "filesystem", "/tmp/pgfile")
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

```mermaid
flowchart LR
  classDef apiClass fill:#bfb
  classDef dbClass fill:#8df
  classDef userClass fill:#fcc
  classDef ingressClass fill:#ffa
  subgraph devpc["Developer PC"]
    subgraph vmware["VMWare Workstation Pro"]
      subgraph ubuntu["Ubuntu 24.04 LTS"]
        direction LR
        db[(DB)]:::dbClass
        subgraph docker["Docker"]
          pgcontainer["PostgreSQL container"]
        end
    ingress:::ingressClass --> GET/movies/list
    subgraph frontend
        direction TB
        GET/movies/list
        POST/movies/add
        GET/user/login
        POST/user/login
        POST/user/create
        GET/user/logout
    end
end
end
    subgraph backend
        direction BT
        api-POST/movies/add/userid["POST/movies/add/{user_id}"]:::apiClass
        api-GET/movies/list/userid["GET/movies/list/{user_id}"]:::apiClass
        api-GET/user/login/username["GET/user/login/{user_name}"]:::apiClass
        api-POST/user/create[POST/user/create]:::apiClass
    end
  end
  GET/movies/list -.-> api-GET/movies/list/userid
  POST/movies/add -.-> api-POST/movies/add/userid
  GET/user/login -.-> api-GET/user/login/username
  POST/user/create -.-> api-POST/user/create
  POST/user/create -.-> api-GET/user/login/username
  GET/user/login -- login --> POST/user/login
  GET/user/login -- create --> POST/user/create
  POST/user/login -- ok --> GET/movies/list
  POST/user/login -- failed --> GET/user/login
  POST/user/create-- ok --> GET/movies/list
  POST/user/create-- failed --> GET/user/login
  GET/user/logout --> GET/user/login
  GET/movies/list -- not logged in --> GET/user/login
  GET/movies/list --> POST/movies/add --> GET/movies/list

api-POST/movies/add/userid -.-> db 
        api-GET/movies/list/userid -.-> db
        api-GET/user/login/username -.-> db
        api-POST/user/create -.-> db



  user((user)):::userClass --> ingress
```



# Chiller API integration test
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