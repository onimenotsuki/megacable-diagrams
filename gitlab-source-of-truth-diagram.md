```mermaid
graph LR
    subgraph DevSpace [Estaciones de Trabajo]
        A[Dev/DevOps] -- "Push Code (IaC)" --> B[GitLab Instance]
    end

    subgraph GitLabOnPrem [GitLab Self-Managed Server]
        B --> C{Pipeline Engine}
        C --> D[(Repository: SSoT)]
        D -- "Validación" --> E[GitLab Runner]
    end

    subgraph DataCenter [Centro de Datos / On-Premise Clusters]
        E -- "Deploy via SSH/API" --> F[Cluster 01: Bare Metal]
        E -- "Deploy via Helm/K8s" --> G[Cluster 02: VMware/K8s]
        E -- "Config Sync" --> H[Cluster 03: Database Farm]
    end

    style GitLabOnPrem fill:#fcece7,stroke:#e24329,stroke-width:2px
    style D fill:#e24329,color:#fff,stroke-width:2px
    style DataCenter fill:#f5f5f5,stroke:#333,stroke-dasharray: 5 5
```