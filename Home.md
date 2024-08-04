graph TD;
    A[Start] --> B[Process];
    B --> C{Decision};
    C -->|Yes| D[Continue];
    C -->|No| E[Stop];