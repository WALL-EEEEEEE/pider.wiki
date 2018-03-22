## Basic Example 
&ensp;&ensp;&ensp;&ensp; The most basic senario for spider is requesting a html page or interface that returns json/xml  as response. Pider supply a greate convient way to make it.

```php
use Pider\Spider;
use Pider\Http\Response;
use Pider\Http\Request;
class BasicSpider extends Spider {
    protected $start_urls = ['https://item.jd.com/1304924.html'];
    protected $domain     = ['www.jd.com'];
    public function start_requests(): array {
        return [new Request(['base_uri'=> "https://item.jd.com/1304924.html"])];
    }
    public function parse(Response $response) {
        echo "The first callback !".PHP_EOL;
        return  new Request(['base_uri'=> 'https://item.jd.com/302813.html'],
                           function($response) { 
                              echo "The second callback !".PHP_EOL;
        });
    }
}
```


