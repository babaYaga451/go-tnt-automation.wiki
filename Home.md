```mermaid
flowchart LR
    D[Discover - walk files]
    S[Sample - reservoir sampling]
    E[Enrich - zip/city lookup]
    A[API Call - validate transit]
    R[Result Writer - JUnit XML]

    c1[[fileCh]]
    c2[[sampleCh]]
    c3[[enrichCh]]
    c4[[resultCh]]

    D --> c1 --> S --> c2 --> E --> c3 --> A --> c4 --> R

    A -. "resultCh full" .-> E
    E -. "enrichCh full" .-> S
    S -. "sampleCh full" .-> D
    D -. "Backpressure slows pipeline" .-> D
```