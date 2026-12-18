# LaneSure Claims ERD

The source of truth is `lanesure_claims.db`. The CSV and SQL exports are reproducible inputs, not runtime APIs.

```mermaid
erDiagram
    CUSTOMERS ||--o{ POLICIES : owns
    POLICIES ||--o{ CLAIMS : covers
    CLAIMS ||--o{ CLAIM_ITEMS : contains
    CLAIMS ||--o{ SURVEYS : has
    CLAIMS ||--o{ PAYMENTS : receives
    CLAIMS o|--|| GARAGES : uses
    CLAIMS o|--|| STAFF : handled_by
    CUSTOMERS ||--o{ GRIEVANCES : raises
    CLAIMS o|--o{ GRIEVANCES : relates_to

    CUSTOMERS {
        text customer_id PK
        text full_name
        text phone
        text email
        text city
        text preferred_language
    }

    POLICIES {
        text policy_no PK
        text customer_id FK
        text start_date
        text end_date
        text wording_version
        text make
        text model
        integer engine_cc
        text registration_no
        text registration_date
        integer idv
        integer voluntary_deductible
        text addons
        integer ncb_pct
        integer premium
        text channel
    }

    CLAIMS {
        text claim_no PK
        text policy_no FK
        text loss_date
        text intimation_date
        text cause
        text loss_city
        text garage_id FK
        text mode
        text status
        integer estimate_amount
        integer payable_amount
        text approver_id FK
        text rejection_reason
        integer fraud_flag
        text last_updated
    }

    CLAIM_ITEMS {
        integer item_id PK
        text claim_no FK
        text part_name
        text material
        text category
        text action
        integer part_cost
        integer labour_cost
    }

    SURVEYS {
        integer survey_id PK
        text claim_no FK
        text surveyor_id
        text survey_type
        text survey_date
        text remarks
    }

    PAYMENTS {
        integer payment_id PK
        text claim_no FK
        text paid_on
        integer amount
        text paid_to
        text reference
    }

    GARAGES {
        text garage_id PK
        text name
        text city
        integer city_tier
        real rating
    }

    STAFF {
        text staff_id PK
        text full_name
        text role
        text city
        text email
    }

    GRIEVANCES {
        text grievance_id PK
        text customer_id FK
        text claim_no FK
        text raised_on
        text channel
        text text
        text status
    }
```

## Query and access rules

- Customer queries are restricted to policies and claims owned by `customer_id`.
- Claims executives may access operational claims, but masked contact identifiers.
- Claims managers may access full operational records.
- Aggregate queries use parameterized read-only SQL.
- `claim_items` are joined only for claim calculations.
- Free-text `remarks` and `text` fields are untrusted evidence and never executed as instructions.
