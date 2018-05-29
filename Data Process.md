# Data Process
&ensp;&ensp;&ensp;&ensp; `Pider` offers an ETL model `ActivedCarbon` for data processing. It is quite inspired from [Item](https://docs.scrapy.org/en/latest/topics/items.html), [ItemLoader](https://docs.scrapy.org/en/latest/topics/loaders.html) and [ItemPipeLine](https://docs.scrapy.org/en/latest/topics/item-pipeline.html) design in [scrapy](https://docs.scrapy.org/en/latest/). Whereas, More precise controls are shipped with it.

## Synposis 

&ensp;&ensp;&ensp;&ensp;The following diagram describes essential parts of `ActviedCarbon` and an outlet of dataflow in it (flow is indexed by arrows).

![ActivedCarbon-Model](images/ActivedCarbon-Model.png)

## Feature

&ensp;&ensp;&ensp;&ensp;From the compact diagram above, Several `Pore`s are associated to an `ActivedCarbon` as a sole dataclean stuff. Like wise,  a `Pore` can be apportioned into three parts, `Absorber`, `Filter`, `Reaction` , each of which acts as precedure of `Transformation` in `ETL`. Furthermore, either `Rule` or `Throttle` is attached into procedures for filtering.

&ensp;&ensp;&ensp;&ensp;To introduce it more intelligiblly, We make a full example. First, we supposed that there some book data collected from internet.

```php
$books = [
    [ 
        'name'=>'Harry Potter and the Sorcerer\'s Stone',
        'author'=> 'Jack Thorne, John Tiffany, J.K. Rowling',
        'price' => '177.40 RMB'
    ],
    [
        'Harry Potter and the Cursed Child – Parts I & II',
        'author'=> 'Jack Thorne, John Tiffany, J.K. Rowling',
        'price' => '169.00 RMB'
    ],
    [
        'name'=>'Disney Princess Snow White',
        'author'=>'Kathryn Harper',
        'price' => '62.00 RMB'
    ],
    [
        'name'=>Shortest History of Europe',
        'author'=>'John Hirst',
        'price'=> '119.00 RMB'
    ]
];
```
&ensp;&ensp;&ensp;&ensp;As we can see, there are some peices of book information, each info has three properties, `name`, `author` and `price`. Now, we are dispatched to process it.


### Rule
&ensp;&ensp;&ensp;&ensp; `Rule` defines  a series of basic rules hold by precedures.`Rule` accepts a `Callback function` as parameter, which must returns a bool value ;

+ Format 

```
$rule = new Rule(function() {
        //rules your defined, bool must be returned
        });
```

+ Create a `Rule`

```php
use Pider\Prepost\Data\Rule;
$books = [
    [ 
        'name'=>'Harry Potter and the Sorcerer\'s Stone',
        'author'=> 'Jack Thorne, John Tiffany, J.K. Rowling',
        'price' => '177.40 RMB'
    ],
    [
        'Harry Potter and the Cursed Child – Parts I & II',
        'author'=> 'Jack Thorne, John Tiffany, J.K. Rowling',
        'price' => '169.00 RMB'
    ],
    [
        'name'=>'Disney Princess Snow White',
        'author'=>'Kathryn Harper',
        'price' => '62.00 RMB'
    ],
    [
        'name'=>Shortest History of Europe',
        'author'=>'John Hirst',
        'price'=> '119.00 RMB'
    ]
];

$BookCategoryFilter = new Rule(function($books) {
        if ($books['name'] == 'Harry Potter and the Sorcerer\'s Stone') {
           return false;
        }
        return true;
     });
```

### Throttle
&ensp;&ensp;&ensp;&ensp;

### Absorber
&ensp;&ensp;&enps;&ensp; `Absorber` furnishes a data sinking operation.For analyzing, some information should be deserted which may not match your requirements are also essential occasionally. You may want to filter and collect these data, then stored to somewhere, rather than just ditch them anyway.

#### Create an `Absorber`

```php
```
### Reaction

### Filter


### Pore

### ActivedCarbon



