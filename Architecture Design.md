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

&ensp;&ensp;&ensp;&ensp; [ActievedCarbon](https://github.com/duanqiaobb/pider/wiki/Data%20Process) component is little same as [Item](https://docs.scrapy.org/en/latest/topics/items.html) , [ItemLoader](https://docs.scrapy.org/en/latest/topics/loaders.html) and  [ItemPipeline](https://docs.scrapy.org/en/latest/topics/item-pipeline.html) in [Scrapy](https://docs.scrapy.org/en/latest/), but it supplies more functionalities.It finally purposes to offer a complete mechanism for data cleaning. 

![ActivedCarbon](images/Architecture-ActivedCarbon.png)

As shown in above prototype, `ActivedCarbon` has a lot of `Pore`s which supply variety `ETL` operation method.

+ Pore

&ensp;&ensp;&ensp;&ensp; `Pore` can be regarded as a container that holds a collection of 
`ETL` handlers, which act data transformation (`Reaction`), data filter(`Filter`), data assimilation(`Absorber`).

+ `Reaction`

&ensp;&ensp;&ensp;&ensp; `Reaction` does transform operation on data.

+ `Absorber`

&ensp;&ensp;&ensp;&ensp; `Absorber` performs a role to collect information, which can be used to analyze.

+ `Filter`

&ensp;&ensp;&ensp;&ensp; If you don't want to process all the data, then you can define a `Filter` to avoid processing invalue data.

> More details in customizing your own `ETL` model, please checkout [`DataProcess` in Pider](https://github.com/duanqiaobb/pider/wiki/Data%20Process)

