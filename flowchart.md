```mermaid
graph TD
    I1[Data Input]

    subgraph T[Transparent]
    direction TB
    P1[FEA]
    P2[Fatigue Analysis
    FatPy]
    end

    P3[Fatigue Solver]

    R1[Results]
    R2[Results]

    B[Benchmark]

    F1@{ shape: doc, label: "Report" }
    F2@{ shape: doc, label: "Paper" }

    I1 --> T
    P1 --> P2

    I1 --> P3

    T --> R1
    P3 --> R2

    R1 --> B
    R2 --> B
    
    B --> F1
    B --> F2
```
