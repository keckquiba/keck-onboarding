```mermaid
flowchart TD
    A["ServiceNow Radiology Onboarding Guide"] --> B["New hardware request"]
    A --> C["Radiologist onboarding request"]

    subgraph P["Purchasing"]
        B --> D["Purchasing enters the requisition in Lawson"]
        D --> E["Department approves in Lawson"]
        E --> F["Supply Chain sends a purchase order to CDW"]
        F --> G["Materials Management receives the shipment"]
        G --> H["Purchasing verifies what arrived"]
    end

    subgraph I["Imaging"]
        C --> J["Account setup and credentialing"]
        C --> K{"Workstation needed?"}
        K -->|"Yes"| L["Imaging Desktop prepares the workstation"]
        K -->|"No"| N["Training"]
        J --> M["Deploy workstation once credentialing is complete and Med ID is available"]
        L --> M
        M --> N
    end

    H -->|"Equipment for this radiologist"| L
    H -->|"Bulk order"| S["Store in inventory"]
    S -->|"Allocate equipment when needed"| L
```