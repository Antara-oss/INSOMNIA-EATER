graph TD
    %% Styling
    classDef target fill:#ffcccc,stroke:#cc0000,stroke-width:2px;
    classDef weapon fill:#cce5ff,stroke:#0066cc,stroke-width:2px;
    classDef simulation fill:#e5ccff,stroke:#6600cc,stroke-width:2px;
    classDef result fill:#ccffcc,stroke:#009933,stroke-width:2px;

    %% Phase 1
    subgraph Phase 1: Target Modeling
        A[Human PRNP Sequence] --> B(Insert D178N Mutation)
        B --> C{AlphaFold-Multimer v3}
        C --> D[Misfolded Prion Trimer Aggregate]
    end
    class A,B,C,D target;

    %% Phase 2
    subgraph Phase 2: Metagenomic Mining
        E[Alkaliphilus oremlandii Proteome] --> F(HMMER Search)
        G[Pfam: PF00082] --> F
        F --> H[Sedolisin-Subtilisin: A8MKI5]
    end
    class E,F,G,H weapon;

    %% Phase 3
    subgraph Phase 3: Attack Simulation
        D -.-> I{In Silico Docking}
        H -.-> I{In Silico Docking}
        I --> J[Protein-Protein Complex]
        J --> K[PAE Score & Interface Analysis]
    end
    class I,J,K simulation;

    %% Conclusion
    K ==> L((Targeted Degradation Confirmed))
    class L result;
