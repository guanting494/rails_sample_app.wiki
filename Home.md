```mermaid
graph TD
    A["reset_school_chapter_progress"] --> B{"Is Mock Environment?"};

    B --> C["Create Mock Data"];
    B --> D["Fetch Real Data"];

    D --> E["ServiceV3::Chapter.get"];

    E --> F{"Determine Service by chapter_id"};

    F --> G["Dentaku Path"];
    F --> H["Soroban Path"];

    G --> I["Get Dentaku Response"];
    I --> J["Dentaku Client Helper"];
    J --> K["gRPC Call to Dentaku"];
    K --> M["External Dentaku Service"];

    M --> N["Receive Dentaku Data"];
    N --> O["Build Chapter Object from Dentaku"];

    H --> P["Soroban Validation"];
    P --> Q["Get Soroban Chapter"];
    Q --> R["Soroban API Client"];
    R --> S["External Soroban Service (HTTP)"];
    S --> T["Receive Soroban Data"];
    T --> U["Get Soroban Progress"];
    U --> V["Receive Soroban Progress"];
    V --> W["Build Chapter Object from Soroban"];

    O --> X["Return Chapter Object"];
    W --> X;
    C --> Y["Return Mock Object"];

    X --> Z["Reset Playback Position"];
    Y --> Z;

    style A fill:#e1f5fe
    style E fill:#f3e5f5
    style G fill:#fff3e0
    style H fill:#fff3e0
    style X fill:#fce4ec
    style Y fill:#fce4ec
```