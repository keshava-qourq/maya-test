# Data Model

<!-- sdlc:auto:start entities -->
### users

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| email | citext unique | False | — | False |
| password_hash | text (argon2id, salted) | False | — | False |
| role | enum(customer,pharmacist,staff,admin) | False | — | False |
| is_verified | boolean | False | — | False |
| is_active | boolean | False | — | False |
| age_confirmed_at | timestamptz | False | — | True |
| privacy_accepted_at | timestamptz | False | — | True |
| privacy_policy_version | int | False | — | True |
| mfa_enabled | boolean | False | — | False |
| mfa_secret_encrypted | text | False | — | True |
| can_view_rx | boolean (grant for non-pharmacist staff) | False | — | False |
| created_at | timestamptz | False | — | False |

### sessions

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| user_id | uuid | False | users.id | False |
| token_hash | text unique (SHA-256 of opaque token) | False | — | False |
| created_at | timestamptz | False | — | False |
| last_seen_at | timestamptz | False | — | False |
| expires_at | timestamptz | False | — | False |
| revoked_at | timestamptz | False | — | True |

### email_tokens

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| user_id | uuid | False | users.id | False |
| purpose | enum(verify_email,reset_password,mfa_challenge) | False | — | False |
| token_hash | text unique | False | — | False |
| expires_at | timestamptz | False | — | False |
| used_at | timestamptz | False | — | True |

### products

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| sku | text unique | False | — | False |
| name | text | False | — | False |
| description | text | False | — | False |
| price_cents | int (USD, check >= 0) | False | — | False |
| image_url | text | False | — | True |
| rx_required | boolean (every item is OTC or Rx, no controlled flag exists) | False | — | False |
| is_active | boolean | False | — | False |
| not_controlled_attested_by | uuid | False | users.id | True |
| not_controlled_attested_at | timestamptz | False | — | True |
| stock_on_hand | int (check >= 0) | False | — | False |
| stock_reserved | int (check >= 0) | False | — | False |
| search_vector | tsvector (GIN index) | False | — | False |
| updated_at | timestamptz | False | — | False |

### stock_movements

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | bigserial | True | — | False |
| product_id | uuid | False | products.id | False |
| delta | int | False | — | False |
| reason | enum(manual_set,adjust,reserve,release,import) | False | — | False |
| order_id | uuid | False | orders.id | True |
| user_id | uuid | False | users.id | True |
| created_at | timestamptz | False | — | False |

### carts

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| user_id | uuid unique | False | users.id | False |
| updated_at | timestamptz | False | — | False |

### cart_items

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| cart_id | uuid | False | carts.id | False |
| product_id | uuid (unique with cart_id) | False | products.id | False |
| quantity | int (check > 0) | False | — | False |

### addresses

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| user_id | uuid | False | users.id | False |
| full_name | text | False | — | False |
| street1 | text | False | — | False |
| street2 | text | False | — | True |
| city | text | False | — | False |
| state | char(2) | False | — | False |
| zip | text | False | — | False |
| country | char(2) check = US | False | — | False |
| phone | text | False | — | False |

### orders

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| order_number | text unique | False | — | False |
| user_id | uuid | False | users.id | False |
| status | enum(draft,pending_payment,awaiting_review,ready_to_fulfil,packed,shipped,cancelled) | False | — | False |
| has_rx | boolean | False | — | False |
| ship_to | jsonb (address snapshot) | False | — | False |
| subtotal_cents | int | False | — | False |
| tax_cents | int | False | — | False |
| tax_rate_bps | int (rate applied) | False | — | False |
| shipping_cents | int | False | — | False |
| total_cents | int | False | — | False |
| currency | char(3) = USD | False | — | False |
| stripe_payment_intent_id | text | False | — | True |
| payment_status | enum(none,authorised,captured,released,failed) | False | — | False |
| auth_expires_at | timestamptz | False | — | True |
| reserve_expires_at | timestamptz | False | — | True |
| health_consent_at | timestamptz | False | — | True |
| carrier | text | False | — | True |
| tracking_number | text | False | — | True |
| shipped_by | uuid | False | users.id | True |
| shipped_at | timestamptz | False | — | True |
| created_at | timestamptz | False | — | False |

### order_items

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| order_id | uuid | False | orders.id | False |
| product_id | uuid | False | products.id | False |
| product_name | text (snapshot) | False | — | False |
| unit_price_cents | int (snapshot) | False | — | False |
| quantity | int | False | — | False |
| rx_required | boolean | False | — | False |

### prescriptions

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| order_id | uuid unique (enforces one prescription per order) | False | orders.id | False |
| source | enum(file,details) | False | — | False |
| s3_key | text | False | — | True |
| original_filename | text | False | — | True |
| content_type | text (application/pdf, image/jpeg, image/png) | False | — | True |
| size_bytes | int | False | — | True |
| prescriber_name | text | False | — | True |
| prescriber_phone | text | False | — | True |
| prescription_details | text | False | — | True |
| review_status | enum(pending,approved,rejected) | False | — | False |
| reviewed_by | uuid | False | users.id | True |
| reviewed_at | timestamptz | False | — | True |
| rejection_reason | text | False | — | True |
| uploaded_at | timestamptz | False | — | False |

### order_notes

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| order_id | uuid | False | orders.id | False |
| author_id | uuid | False | users.id | False |
| note | text (counselling note, pharmacist and admin only) | False | — | False |
| created_at | timestamptz | False | — | False |

### audit_log

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | bigserial | True | — | False |
| actor_user_id | uuid | False | users.id | False |
| action | enum(view_prescription,download_prescription,view_order_health,approve,reject,add_note,capture_failed) | False | — | False |
| order_id | uuid | False | orders.id | True |
| entity_type | text | False | — | False |
| entity_id | text | False | — | True |
| metadata | jsonb | False | — | True |
| created_at | timestamptz | False | — | False |

### tax_rates

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| state | char(2) unique, null for the default flat rate | False | — | True |
| rate_bps | int | False | — | False |

### licensed_states

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| state | char(2) | True | — | False |

### app_settings

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| key | text (flat_shipping_cents, pharmacy_license, pharmacist_in_charge) | True | — | False |
| value | jsonb | False | — | False |
| updated_by | uuid | False | users.id | True |
| updated_at | timestamptz | False | — | False |

### content_pages

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| slug | text (privacy-policy) | True | — | False |
| title | text | False | — | False |
| body | text | False | — | False |
| version | int | False | — | False |
| updated_by | uuid | False | users.id | True |
| updated_at | timestamptz | False | — | False |

### email_log

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | bigserial | True | — | False |
| user_id | uuid | False | users.id | True |
| order_id | uuid | False | orders.id | True |
| template | text | False | — | False |
| status | enum(sent,failed) | False | — | False |
| error | text | False | — | True |
| created_at | timestamptz | False | — | False |
<!-- sdlc:auto:end entities -->

<!-- sdlc:auto:start relationships -->
| Source | Target | Type |
|---|---|---|
| users | sessions | one-to-many |
| users | email_tokens | one-to-many |
| users | carts | one-to-one |
| carts | cart_items | one-to-many |
| products | cart_items | one-to-many |
| users | addresses | one-to-many |
| users | orders | one-to-many |
| orders | order_items | one-to-many |
| products | order_items | one-to-many |
| orders | prescriptions | one-to-one |
| orders | order_notes | one-to-many |
| products | stock_movements | one-to-many |
| orders | stock_movements | one-to-many |
| users | audit_log | one-to-many |
| orders | audit_log | one-to-many |
| orders | email_log | one-to-many |
<!-- sdlc:auto:end relationships -->

<!-- sdlc:auto:start er-diagram -->
```mermaid
erDiagram
  users {
    uuid id PK
    citext_unique email
    text__argon2id__salted_ password_hash
    enum_customer_pharmacist_staff_admin_ role
    boolean is_verified
    boolean is_active
    timestamptz age_confirmed_at
    timestamptz privacy_accepted_at
    int privacy_policy_version
    boolean mfa_enabled
    text mfa_secret_encrypted
    boolean__grant_for_non_pharmacist_staff_ can_view_rx
    timestamptz created_at
  }
  sessions {
    uuid id PK
    uuid user_id FK
    text_unique__SHA_256_of_opaque_token_ token_hash
    timestamptz created_at
    timestamptz last_seen_at
    timestamptz expires_at
    timestamptz revoked_at
  }
  email_tokens {
    uuid id PK
    uuid user_id FK
    enum_verify_email_reset_password_mfa_challenge_ purpose
    text_unique token_hash
    timestamptz expires_at
    timestamptz used_at
  }
  products {
    uuid id PK
    text_unique sku
    text name
    text description
    int__USD__check____0_ price_cents
    text image_url
    boolean__every_item_is_OTC_or_Rx__no_controlled_flag_exists_ rx_required
    boolean is_active
    uuid not_controlled_attested_by FK
    timestamptz not_controlled_attested_at
    int__check____0_ stock_on_hand
    int__check____0_ stock_reserved
    tsvector__GIN_index_ search_vector
    timestamptz updated_at
  }
  stock_movements {
    bigserial id PK
    uuid product_id FK
    int delta
    enum_manual_set_adjust_reserve_release_import_ reason
    uuid order_id FK
    uuid user_id FK
    timestamptz created_at
  }
  carts {
    uuid id PK
    uuid_unique user_id FK
    timestamptz updated_at
  }
  cart_items {
    uuid id PK
    uuid cart_id FK
    uuid__unique_with_cart_id_ product_id FK
    int__check___0_ quantity
  }
  addresses {
    uuid id PK
    uuid user_id FK
    text full_name
    text street1
    text street2
    text city
    char_2_ state
    text zip
    char_2__check___US country
    text phone
  }
  orders {
    uuid id PK
    text_unique order_number
    uuid user_id FK
    enum_draft_pending_payment_awaiting_review_ready_to_fulfil_packed_shipped_cancelled_ status
    boolean has_rx
    jsonb__address_snapshot_ ship_to
    int subtotal_cents
    int tax_cents
    int__rate_applied_ tax_rate_bps
    int shipping_cents
    int total_cents
    char_3____USD currency
    text stripe_payment_intent_id
    enum_none_authorised_captured_released_failed_ payment_status
    timestamptz auth_expires_at
    timestamptz reserve_expires_at
    timestamptz health_consent_at
    text carrier
    text tracking_number
    uuid shipped_by FK
    timestamptz shipped_at
    timestamptz created_at
  }
  order_items {
    uuid id PK
    uuid order_id FK
    uuid product_id FK
    text__snapshot_ product_name
    int__snapshot_ unit_price_cents
    int quantity
    boolean rx_required
  }
  prescriptions {
    uuid id PK
    uuid_unique__enforces_one_prescription_per_order_ order_id FK
    enum_file_details_ source
    text s3_key
    text original_filename
    text__application_pdf__image_jpeg__image_png_ content_type
    int size_bytes
    text prescriber_name
    text prescriber_phone
    text prescription_details
    enum_pending_approved_rejected_ review_status
    uuid reviewed_by FK
    timestamptz reviewed_at
    text rejection_reason
    timestamptz uploaded_at
  }
  order_notes {
    uuid id PK
    uuid order_id FK
    uuid author_id FK
    text__counselling_note__pharmacist_and_admin_only_ note
    timestamptz created_at
  }
  audit_log {
    bigserial id PK
    uuid actor_user_id FK
    enum_view_prescription_download_prescription_view_order_health_approve_reject_add_note_capture_failed_ action
    uuid order_id FK
    text entity_type
    text entity_id
    jsonb metadata
    timestamptz created_at
  }
  tax_rates {
    uuid id PK
    char_2__unique__null_for_the_default_flat_rate state
    int rate_bps
  }
  licensed_states {
    char_2_ state PK
  }
  app_settings {
    text__flat_shipping_cents__pharmacy_license__pharmacist_in_charge_ key PK
    jsonb value
    uuid updated_by FK
    timestamptz updated_at
  }
  content_pages {
    text__privacy_policy_ slug PK
    text title
    text body
    int version
    uuid updated_by FK
    timestamptz updated_at
  }
  email_log {
    bigserial id PK
    uuid user_id FK
    uuid order_id FK
    text template
    enum_sent_failed_ status
    text error
    timestamptz created_at
  }
  users ||--o{ sessions : "one-to-many"
  users ||--o{ email_tokens : "one-to-many"
  users ||--|| carts : "one-to-one"
  carts ||--o{ cart_items : "one-to-many"
  products ||--o{ cart_items : "one-to-many"
  users ||--o{ addresses : "one-to-many"
  users ||--o{ orders : "one-to-many"
  orders ||--o{ order_items : "one-to-many"
  products ||--o{ order_items : "one-to-many"
  orders ||--|| prescriptions : "one-to-one"
  orders ||--o{ order_notes : "one-to-many"
  products ||--o{ stock_movements : "one-to-many"
  orders ||--o{ stock_movements : "one-to-many"
  users ||--o{ audit_log : "one-to-many"
  orders ||--o{ audit_log : "one-to-many"
  orders ||--o{ email_log : "one-to-many"
```
<!-- sdlc:auto:end er-diagram -->
