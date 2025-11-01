# Models – Products & Categories

## 1️⃣ Category Model

```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Spatie\Translatable\HasTranslations;

class Category extends Model
{
    use HasTranslations;

    public $translatable = ['name'];

    protected $fillable = ['name'];

    public function products()
    {
        return $this->hasMany(Product::class);
    }
}
```
### Usage Example:
```php
// Create a category
$category = Category::create([
    'name' => ['fa' => 'لوازم پزشکی', 'en' => 'Medical Equipment']
]);

// Retrieve English name
echo $category->getTranslation('name', 'en'); // Medical Equipment
```

## 2️⃣ Product Model

```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Spatie\Translatable\HasTranslations;

class Product extends Model
{
    use HasTranslations;

    public $translatable = ['title', 'description'];

    protected $fillable = [
        'category_id',
        'title',
        'description',
        'price',
        'stock',
        'type'
    ];

    public function category()
    {
        return $this->belongsTo(Category::class);
    }
}
```

### Usage Example:
```php
// Create a simple product
$product = Product::create([
    'category_id' => $category->id,
    'title' => ['fa' => 'گوشی پزشکی', 'en' => 'Stethoscope'],
    'description' => ['fa' => 'توضیح فارسی', 'en' => 'English description'],
    'price' => 250000,
    'stock' => 10,
    'type' => 'simple'
]);

// Access translation
echo $product->getTranslation('title', 'en'); // Stethoscope
$product->setTranslation('title', 'fr', 'Stéthoscope');
$product->save();
```
# Models – Attributes & Variations

## 1️⃣ Attribute Model

```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Spatie\Translatable\HasTranslations;

class Attribute extends Model
{
    use HasTranslations;

    public $translatable = ['name'];

    protected $fillable = ['name'];

    public function values()
    {
        return $this->hasMany(AttributeValue::class);
    }
}
```
### Usage Example:

```php
// Create a new attribute
$colorAttribute = Attribute::create([
    'name' => ['fa' => 'رنگ', 'en' => 'Color']
]);

// Access translation
echo $colorAttribute->getTranslation('name', 'en'); // Color
```
## 2️⃣ AttributeValue Model
```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Spatie\Translatable\HasTranslations;

class AttributeValue extends Model
{
    use HasTranslations;

    public $translatable = ['value'];

    protected $fillable = ['attribute_id', 'value'];

    public function attribute()
    {
        return $this->belongsTo(Attribute::class);
    }
}
```
### Usage Example:

```php
// Create a value for Color attribute
$redValue = AttributeValue::create([
    'attribute_id' => $colorAttribute->id,
    'value' => ['fa' => 'قرمز', 'en' => 'Red']
]);

// Access translation
echo $redValue->getTranslation('value', 'en'); // Red
```
## 3️⃣ Variation Model
```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Variation extends Model
{
    protected $fillable = [
        'product_id',
        'sku',
        'price',
        'stock',
        'options'
    ];

    protected $casts = [
        'options' => 'array' // JSON field for attribute-value pairs
    ];

    public function product()
    {
        return $this->belongsTo(Product::class);
    }
}
```
### Usage Example:

```php
// Create a variation for a product
$variation = Variation::create([
    'product_id' => $product->id,
    'sku' => 'STETHO-RED-M',
    'price' => 260000,
    'stock' => 5,
    'options' => [
        'color' => $redValue->id,
        'size' => 'M'
    ]
]);

// Access variation options
$options = $variation->options;
echo $options['color']; // AttributeValue id
```
## Relationships Overview

Product hasMany Variations

Variation belongsTo Product

Attribute hasMany AttributeValues

AttributeValue belongsTo Attribute

### Notes:

options in Variation stores attribute-value pairs in JSON for flexibility.

Multi-language support for attributes and values handled via Spatie Translatable.

This structure allows any number of attributes and variations per product.