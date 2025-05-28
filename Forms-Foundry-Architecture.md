```mermaid

graph TD
    subgraph Authentication
        Keycloak["Keycloak (SSO)"]
    end

    subgraph FormFoundry System
        TemplateRepository["Template Repository (Node.js/Express & React)"]
        TemplateRepoPatroniCluster["Template Repo Patroni Cluster (PostgreSQL HA)"]
        CommunicationLayer["Communication Layer (Node.js Service)"]
        Kiln["Kiln (React/Carbon Front-end)"]
    end

    ICM["ICM (Integrated Case Management)"]

    %% Connections
    Keycloak -- User Auth & API Protection --> TemplateRepository
    Keycloak -- User Auth --> Kiln
    Keycloak -- API Protection (JWT) --> CommunicationLayer

    TemplateRepository -- Stores & Manages --> TemplateRepoPatroniCluster
    TemplateRepoPatroniCluster -- Provides Data For --> TemplateRepository

    TemplateRepository -- Provides JSON Templates --> CommunicationLayer
    CommunicationLayer -- Fetches & Populates Data --> ICM
    ICM -- Provides Data To --> CommunicationLayer
    CommunicationLayer -- Provides Data & Orchestration --> Kiln

    Kiln -- Renders Forms From --> TemplateRepository
    Kiln -- Interacts With --> CommunicationLayer

```