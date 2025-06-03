## Current Conversion Workflow

```mermaid
graph TD
    A[XFA Form] --> B{ADZE + Mapping File};
    B --> C[JSON Metadata];
    C --> D{Manual Copy-Paste};
    D --> E[KLAMM Instance];
    E --> F{Export};
    F --> G[FormFoundry JSON Template];
    G --> H{Save};
    H --> I[Template Repository];
    I --> J[Kiln];

    %% Descriptions (optional, but helpful for clarity)
    classDef process fill:#222,stroke:#333,stroke-width:2px;
    class B,D,F,H process;

```