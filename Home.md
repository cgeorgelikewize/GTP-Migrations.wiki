Welcome to the GTP-Migrations wiki!

## Current Flow

```mermaid
flowchart LR
    %% Swimlanes
    subgraph RP[Rogers Portal]
        A(Start)
    end

    subgraph H[HITS]
        B[SSO to PSS Portal<br/>Store without customer context]
        C[Pick the equipments to ship]
        D[Scan wrapped label<br/>to add to package]
        E[Create Package]
        F[Confirm & Print Label]
    end

    subgraph C1[Courier]
        G[Shipping Label]
        H1[Schedule Pickup]
    end

    Z(End)

    %% Flow
    A --> B --> C --> D --> E --> F --> Z

    %% External interactions
    E -->|Get Shipping Label| G
    F --> H1
```

## Future Flow

```mermaid
flowchart LR
    %% Swimlanes
    subgraph RP[Rogers Portal]
        A([Start])
    end

    subgraph H[HITS]
        B[SSO to PSS Portal<br/>Store without customer context]
        C[Pick the equipments to ship]
        D[Scan wrapped label<br/>to add to package]
        E[Create Package]
        F[Confirm]
        F2[Print Label]
    end

    subgraph G[GTP]
        G1[Create BoxKit<br/>Pass BoxRMA + TradeNumbers/IMEIs]
        G2[Call NetSuite<br/>Create ASN]
        G3[Return response to HITS]
    end

    subgraph N[NetSuite]
        N1[Create ASN]
    end

    subgraph CR[Courier]
        H1[Shipping Label]
        H2[Schedule Pickup]
    end

    Z([End])

    %% Main flow
    A --> B --> C --> D --> E --> F
    F -->|Create BoxKit request| G1
    G1 --> G2
    G2 --> N1
    N1 -->|ASN response| G3
    G3 -->|Success response| F2
    E -->|Get Shipping Label| H1
    F2 --> H2
    F2 --> Z
```