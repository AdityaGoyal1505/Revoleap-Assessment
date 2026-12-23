```mermaid
flowchart TD
    A["Developer commits code"] --> B["GitHub Actions Trigger"]
    B --> C["Run Unit and Integration Tests"]
    C --> D{"Tests Passed?"}

    D -->|No| E["Stop Pipeline and Notify"]
    D -->|Yes| F["Build Docker Image"]

    F --> G["Push Image to Amazon ECR"]
    G --> H["Deploy to ECS Staging"]
    H --> I["Run Staging Health Checks"]

    I --> J{"Health Check Passed?"}
    J -->|No| K["Stop Release and Notify"]
    J -->|Yes| L["Manual Production Approval"]

    L --> M["Deploy to ECS Production"]
    M --> N["Production Health Check"]

    N --> O{"Healthy?"}
    O -->|Yes| P["Release Successful"]
    O -->|No| Q["Rollback to Previous Known-Good Image"]
    Q --> R["Verify Recovery and Notify"]
```