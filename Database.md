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

# Attributes and Variations

## 1️⃣ attributes Table

| Field       | Type   | Description |
|------------|--------|-------------|
| id         | bigint | Primary key |
| name       | json   | Attribute name in multiple languages, e.g., {"fa": "رنگ", "en": "Color"} |
| created_at | timestamp | Record creation timestamp |
| updated_at | timestamp | Record update timestamp |

**Notes:**
- `name` field uses JSON for multi-language support.
- Examples: color, size, material.

---

## 2️⃣ attribute_values Table

| Field        | Type   | Description |
|-------------|--------|-------------|
| id          | bigint | Primary key |
| attribute_id| foreignId | References `attributes.id` |
| value       | json   | Attribute value in multiple languages, e.g., {"fa": "قرمز", "en": "Red"} |
| created_at  | timestamp | Record creation timestamp |
| updated_at  | timestamp | Record update timestamp |

**Notes:**
- Each attribute can have multiple values.
- JSON allows multi-language support for each value.

---

## 3️⃣ variations Table

| Field       | Type   | Description |
|------------|--------|-------------|
| id         | bigint | Primary key |
| product_id | foreignId | References `products.id` |
| sku        | string | Unique SKU code |
| price      | decimal(10,2) | Price for this variation (nullable, override base price) |
| stock      | integer | Stock for this variation |
| options    | json   | Attribute values JSON, e.g., {"color":"red","size":"M"} |
| created_at | timestamp | Record creation timestamp |
| updated_at | timestamp | Record update timestamp |

**Notes:**
- `options` field stores all attribute-value pairs for this variation.
- Multi-language handled through `attribute_values` table.
- Flexible for any number of attributes and variations.

---

## Relationships

- Product `hasMany` Variations
- Variation `belongsTo` Product
- Product `hasManyThrough` Attributes (optional helper)
- Attribute `hasMany` AttributeValues

