# Database – Products & Categories

## 1️⃣ categories Table

| Field       | Type   | Description |
|------------|--------|-------------|
| id         | bigint | Primary key |
| name       | json   | Category name in multiple languages, e.g., {"fa": "لوازم پزشکی", "en": "Medical Equipment"} |
| created_at | timestamp | Record creation timestamp |
| updated_at | timestamp | Record update timestamp |

**Notes:**
- `name` field uses JSON to store translations.
- Spatie Translatable package handles reading/writing translations via Eloquent.
- Example value: `{"fa": "لوازم پزشکی", "en": "Medical Equipment"}`

---

## 2️⃣ products Table

| Field       | Type   | Description |
|------------|--------|-------------|
| id         | bigint | Primary key |
| category_id| foreignId | References `categories.id` (cascade on delete) |
| title      | json   | Product title in multiple languages |
| description| json   | Product description in multiple languages (nullable) |
| price      | decimal(10,2) | Base price for simple products |
| stock      | integer | Overall stock for simple products |
| type       | enum('simple','variable') | Product type: simple or variable |
| created_at | timestamp | Record creation timestamp |
| updated_at | timestamp | Record update timestamp |

**Notes:**
- `title` and `description` fields are JSON and managed by Spatie package.
- For variable products, the actual stock/price is defined in the `variations` table.

---

## Relationships

- Category `hasMany` Products
- Product `belongsTo` Category
