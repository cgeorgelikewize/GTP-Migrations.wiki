```mermaid
sequenceDiagram
    participant HITS
    participant GTP
    participant Netsuite
    participant Boomi
    participant Infios
    participant Easypost
  
    


    HITS->>+GTP: Get Estimate (List of SKUs)
    GTP-->>-HITS: Estimate Response

    HITS->>+GTP: Get Questions (SKU)
    GTP-->>-HITS: Questions

    HITS->>+GTP: Get Quote (SKU, Answers)
    GTP-->>-HITS: Quote / Eligibility

    HITS->>+GTP: Create Quote (SKU, Answers)
    GTP-->>-HITS: Quote / Eligibility

    HITS->>+GTP: Apply Promotion (Quote ID, Coupon Code, TradeUP SKU)
    GTP-->>-HITS: Quote / Promotion Value

    HITS->>+GTP: Confirm Trade
    GTP->>+Netsuite: Create PO (Consent Reject)
    Netsuite-->>-GTP: Ack
    GTP->>+Infios: Create ASN
    Infios-->>-GTP: Ack
    GTP-->>-HITS: Trade ID
    
    HITS->>+GTP: Create BoxKit 
    GTP->>+Boomi: Request Tracking Label
    Boomi->>+Easypost: Request Tracking Label
    Easypost-->>-Boomi: Tracking Number, Label
    Boomi-->>-GTP: Tracking Number, Label
    GTP->>+Netsuite: Create SO
    Netsuite-->-GTP: SO Response
    GTP-->>-HITS: BoxKit / SO Confirmed

    HITS->>+GTP: Box Replenishment 
    GTP->>+Netsuite: Create SO
    Netsuite-->-GTP: SO Response
    GTP-->>-HITS: SO Confirmed


    HITS->>+GTP: Create Bulk Box (BoxRMA, Devices)
    GTP->>+Infios: Create ASN
    Infios-->-GTP: ASN Response
    GTP-->>-HITS: ASN Confirmed

  
    
    HITS->>+GTP: Create Label
    GTP->>+Boomi: Request Tracking Label
    Boomi->>+Easypost: Request Tracking Label
    Easypost-->>-Boomi: Tracking Number, Label
    Boomi-->>-GTP: Tracking Number, Label
    GTP-->>-HITS: Label

    Note over HITS, Netsuite: Inspection & Return

    Netsuite->>+GTP: Lock Status, Received, Dock Scan
    GTP-->>-Netsuite: Ack

    Netsuite->>+GTP: Device Inspection Status (submit Assessment)
    GTP-->>-Netsuite: Hold/Accept

    GTP-->>HITS: Trade Update (webhook) (ASN, Grade, status update, quote value)

    HITS->>+GTP: Order Detail Request
    GTP-->>-HITS: Order Detail Response

    HITS->>+GTP: Update (Consent Accept)
    GTP->>+Netsuite: Update (Consent Accept)
    Netsuite-->>-GTP: Ack
    GTP-->>-HITS: Ack

    HITS->>+GTP: Update (Consent Reject)
    GTP->>+Netsuite: Update (Consent Reject)
    Netsuite-->>-GTP: Ack
    GTP->>+Netsuite: Create SO
    Netsuite-->>-GTP: Ack
    GTP-->>-HITS: Ack
 ```