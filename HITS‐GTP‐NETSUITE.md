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

    HITS->>+GTP: Apply Promotion (Quote ID, Coupon Code, TradeUP SKU)
    GTP-->>-HITS: Quote / Promotion Value

    HITS->>+GTP: Confirm Trade
    GTP->>+NetSuite: Create PO (Consent Reject)
    NetSuite-->>-GTP: Ack
    GTP->>+NetSuite: Create ASN
    NetSuite-->>-GTP: Ack
    GTP-->>-HITS: Trade ID
    

    HITS->>+GTP: Create BoxKit (BoxRMA, Devices)
    GTP->>+NetSuite: Create ASN
    NetSuite-->-GTP: ASN Response
    GTP-->>-HITS: BoxKit / ASN Confirmed
    

    HITS->>+Courier: Request Tracking Label
    Courier-->>-HITS: Tracking Number
    

    Note over HITS, NetSuite: Inspection & Return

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