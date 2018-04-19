## Architecture

#### Core

&ensp;&ensp;&ensp;&ensp;The following diagram shows an overview of how pider interacts with different components and an outline of data flow that takes place inside the framework.

![Pider](images/Architecture-Pider.png)

##### Spiders

&ensp;&ensp;&ensp;&ensp; The Spiders is responsible for providing an interface [Spider]() for programmer to customize their crawlers under different senarios.

##### Kernel

&ensp;&ensp;&ensp;&ensp; [Kernel]() is responsible for controlling the data flow between all of components and modules , and triggering events when certain actions occur.


#### Components

##### ActivedCarbon

&ensp;&ensp;&ensp;&ensp; [ActievedCarbon]() component is little same as [Item](https://docs.scrapy.org/en/latest/topics/items.html) and [ItemPipeline](https://docs.scrapy.org/en/latest/topics/item-pipeline.html) in [Scrapy](https://docs.scrapy.org/en/latest/), but it supplys more functionalities.It finally purposes to offer a complementary mechanism for data cleaning. 

![ActivedCarbon](images/Architecture-ActivedCarbon.png)

