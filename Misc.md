## Force HTTPS Url Generation
Put the following at the bottom of the map function of your RouteServiceProvider.php

```php
app('Dingo\Api\Routing\UrlGenerator')->forceScheme('https'); 
```