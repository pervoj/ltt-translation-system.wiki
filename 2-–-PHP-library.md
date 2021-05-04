Using of the PHP library is simple. First download PHP class from GitHub repo and include it in your PHP script:

```php
include_once("ltt-php-library_version.php");
```

Create instance of the `LTTGetter` class:

```php
$ltt = new LTTGetter("path/to/your/ltt/directory", "language_code");
```

So it can looks like this:

```php
$ltt = new LTTGetter("langs", "en");
```

To get translation text, write:

```php
$ltt->getText("translation code")
```

This method returns you the text.

Other useful methods are coming soon... :)