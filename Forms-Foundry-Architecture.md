```mermaid

graph TD
    subgraph Authentication
        Keycloak["Keycloak (SSO)"]
    end

    subgraph FormFoundry System
        TemplateRepository["Template Repository"]
        TemplateRepoPatroniCluster["Template Database"]
        CommunicationLayer["Proxy"]
        Kiln["Kiln Presenter"]
    end

    ICM["ICM (Integrated Case Management)"]

    %% Connections
    Keycloak -- Auth --> TemplateRepository
    Keycloak -- Auth --> Kiln
    Keycloak -- Auth --> CommunicationLayer

    TemplateRepository -- JSON --> TemplateRepoPatroniCluster
    TemplateRepoPatroniCluster -- JSON --> TemplateRepository

    TemplateRepository -- JSON Templates --> CommunicationLayer
    CommunicationLayer <-- Form Data --> ICM
    CommunicationLayer <-- Form Data --> Kiln

    Kiln -- Renders Forms From --> TemplateRepository
    Kiln <-- Form Data --> CommunicationLayer

```