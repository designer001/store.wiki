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