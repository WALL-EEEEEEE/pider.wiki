# Data Process
&ensp;&ensp;&ensp;&ensp; `Pider` offers an ETL model `ActivedCarbon` for data processing. It is quite inspired from [Item](https://docs.scrapy.org/en/latest/topics/items.html), [ItemLoader](https://docs.scrapy.org/en/latest/topics/loaders.html) and [ItemPipeLine](https://docs.scrapy.org/en/latest/topics/item-pipeline.html) design in [scrapy](https://docs.scrapy.org/en/latest/). Whereas, More precise controls are shipped with it.

## Synposis 

&ensp;&ensp;&ensp;&ensp;The following diagram describes essential parts of `ActviedCarbon` and an outlets of dataflow in it(flow is indexed by arrows).

![ActivedCarbon-Model](images/ActivedCarbon-Model.png)

## Feature

&ensp;&ensp;&ensp;&ensp;From the compact diagram above, Several `Pore`s are associated to an `ActivedCarbon` as a sole dataclean stuff. Like wise,  a `Pore` can be apportioned into three parts, `Absorber`, `Filter`, `Reaction` , each of which acts as precedure of `ETL`. Furthermore, either `Rule` or `Throttle` is attached into procedures for filtering.


+ Absorber

+ Reaction

+ Filter



