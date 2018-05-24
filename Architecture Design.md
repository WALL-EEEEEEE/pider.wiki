## Architecture

#### 1. Core

&ensp;&ensp;&ensp;&ensp;The following diagram shows an overview of how pider interacts with different components and an outline of data flow that takes place inside the framework.

![Pider](images/Architecture-Pider.png)

###### Spiders

&ensp;&ensp;&ensp;&ensp; The Spiders is responsible for providing an interface [Spider]() for programmer to customize their crawlers under different senarios.

###### Kernel

&ensp;&ensp;&ensp;&ensp; The [Kernel]() is responsible for controlling the data flow between all of components and modules , and triggering events when certain actions occur.


#### 2. Components

###### ActivedCarbon

&ensp;&ensp;&ensp;&ensp; [ActievedCarbon]() component is little same as [Item](https://docs.scrapy.org/en/latest/topics/items.html) and [ItemPipeline](https://docs.scrapy.org/en/latest/topics/item-pipeline.html) in [Scrapy](https://docs.scrapy.org/en/latest/), but it supplies more functionalities.It finally purposes to offer a complete mechanism for data cleaning. 

![ActivedCarbon](images/Architecture-ActivedCarbon.png)

As shown in above prototype, `ActivedCarbon` has a lot of `Pore`s which supply variety `ETL` operation method.

+ Pore

&ensp;&ensp;&ensp;&ensp; `Pore` can be regarded as a container that holds a collection of 
`ETL` handlers, which act data transformation (`Reaction`), data filter(`Filter`), data assimilation(`Absorber`).

+ `Reaction`

&ensp;&ensp;&ensp;&ensp; `Reaction` does transform operation on data.

> A `Reaction` Example

```php
class GrapeWineColorPore extends Pore {
    
    protected function selfFeatures():array {
       $WineColorPropertyExist = new Throttle(function($data) {
            $subdata = [];
            foreach($data as $p_name => $p_value ) {
                if (preg_match('/颜色/i',$p_name)) {
                    $subdata[$p_name] = $p_value;
                }
            }
            return $subdata;
        });

        $GragulateReaction = new class($WineColorPropertyExist) extends Reaction {
            public function react(array $data,Pore $pore):array {
                $clean_data = [];
                if (count($data) == 0) {
                    $clean_data['color_ch'] = '';
                    $clean_data['color_en'] = '';
                } else if (count($data) == 1){
                    foreach($data as $key => $value) {
                        $clean_data['color_ch']  = $value;
                        $clean_data['color_en']  = '';
                    }
                } else {
                }
                return $clean_data;
            }
        };
        return ['reaction'=>[$GragulateReaction],'filter'=>[],'absorber'=>[]];
    }
}

```


+ `Absorber`

&ensp;&ensp;&ensp;&ensp;

+ `Filter`

&ensp;&ensp;&ensp;&ensp;

