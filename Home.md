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

```mermaid
sequenceDiagram
    participant HITS
    participant CE
    participant RLS
    participant JDE
    participant Courier

    %% Initial Quote Flow
    HITS->>CE: Get Estimate (List of SKUs)
    CE-->>HITS: Estimate Response

    HITS->>CE: Get Questions (SKU)
    CE-->>HITS: Questions

    HITS->>CE: Get Quote (SKU, Answers)
    CE-->>HITS: Device Info

    HITS->>CE: Get Quote (TradeId)
    CE-->>HITS: Quote / Eligibility

    HITS->>CE: Confirm
    CE-->>HITS:

    %% Order Export / ASN
    HITS->>RLS: Order Export (ASN / RMA, TradeId)
    RLS-->>HITS: ASN Created

    HITS->>RLS: Cancel ASN
    CE-->>HITS:

    HITS->>CE: Cancel Trade
    CE-->>HITS:

    %% Shipping
    HITS->>Courier: Request Tracking Label
    Courier-->>HITS: Tracking Number

    HITS->>RLS: Package (Tracking)
    RLS-->>HITS:

    %% Inspection / Return Processing
    RLS->>CE: Triage Questions
    CE-->>RLS: Questions

    RLS->>CE: Device Inspection Status
    CE-->>RLS: Value

    RLS->>HITS: Process Return Equipment (ASN, grade)
    HITS-->>RLS:

    HITS->>CE: Order Detail
    CE-->>HITS: Questions, Answers, Value, Grade, Error Codes

    HITS->>CE: Update (Consent Accept/Reject)
    CE-->>HITS:
    %% Final Disposition
    HITS->>JDE: Disposition Value
    JDE-->>HITS:
```


```mermaid
sequenceDiagram
    participant HITS
    participant GTP
    participant NetSuite
    participant Courier
    


    HITS->>+GTP: Get Estimate (List of SKUs)
    GTP-->>-HITS: Estimate Response

    HITS->>+GTP: Get Questions (SKU)
    GTP-->>-HITS: Questions

    HITS->>+GTP: Get Quote (SKU, Answers)
    GTP-->>-HITS: Quote ID

    HITS->>+GTP: Get Quote (Quote ID)
    GTP-->>-HITS: Quote / Eligibility

    HITS->>+GTP: Confirm Trade
    GTP-->>-HITS: Trade ID
    

 
    Note over HITS, NetSuite: ASN via GTP

    HITS->>+GTP: Create BoxKit (BoxRMA, Devices)
    GTP->>+NetSuite: Create ASN
    NetSuite-->-GTP: ASN Response
    GTP-->>-HITS: BoxKit / ASN Confirmed
    


    Note over HITS, Courier: Shipping

    HITS->>+Courier: Request Tracking Label
    Courier-->>-HITS: Tracking Number
    

    Note over GTP, NetSuite: Inspection & Return

    NetSuite->>+GTP: Lock Status
    GTP-->>-NetSuite: Ack

    NetSuite->>+GTP: Device Inspection Status
    GTP-->>-NetSuite: Hold/Accept

    GTP-->>HITS: Trade Update (webhook) (ASN, Grade, status update, quote value)

    HITS->>+GTP: Order Detail Request
    GTP-->>-HITS: Order Detail Response

    HITS->>+GTP: Update (Consent Accept)
    GTP->>+NetSuite: Update (Consent Accept)
    NetSuite-->>-GTP: Ack
    GTP-->>-HITS: Ack

    HITS->>+GTP: Update (Consent Reject)
    GTP->>+NetSuite: Update (Consent Reject)
    NetSuite-->>-GTP: Ack
    GTP->>+NetSuite: Create SO
    NetSuite-->>-GTP: Ack
    GTP-->>-HITS: Ack
    
```