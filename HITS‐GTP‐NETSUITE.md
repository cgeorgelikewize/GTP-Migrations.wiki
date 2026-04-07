```mermaid
sequenceDiagram
    participant HITS
    participant GTP
    participant NetSuite
    participant Boomi
    participant Infios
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
    GTP->>+Infios: Create ASN
    Infios-->>-GTP: Ack
    GTP-->>-HITS: Trade ID
    
    HITS->>+GTP: Create Bulk Box (BoxRMA, Devices)
    GTP->>+Infios: Create ASN
    Infios-->-GTP: ASN Response
    GTP-->>-HITS: ASN Confirmed

    HITS->>+GTP: Create BoxKit 
    GTP->>+Boomi: Request Tracking Label
    Boomi->>+Courier: Request Tracking Label
    Courier-->>-Boomi: Tracking Number, Label
    Boomi-->>-GTP: Tracking Number, Label
    GTP->>+Netsuite: Create SO
    Netsuite-->-GTP: SO Response
    GTP-->>-HITS: BoxKit / SO Confirmed
    
    HITS->>+GTP: Create Label
    GTP->>+Boomi: Request Tracking Label
    Boomi->>+Courier: Request Tracking Label
    Courier-->>-Boomi: Tracking Number, Label
    Boomi-->>-GTP: Tracking Number, Label
    GTP-->>-HITS: Label

    Note over HITS, NetSuite: Inspection & Return

    NetSuite->>+GTP: Lock Status, Received, Dock Scan
    GTP-->>-NetSuite: Ack

    NetSuite->>+GTP: Device Inspection Status (submit Assessment)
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