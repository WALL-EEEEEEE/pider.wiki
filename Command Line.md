# Command Line

&ensp;&ensp;&ensp;&ensp; `pider` framework shipped with serveral commands for multiple purposes and each one accepts a different set of arguments and options.

### `pider`

&ensp;&ensp;&ensp;&ensp; `pider` command  is used to manage spiders.

```shell
[root@41f16764df90 pider]# ./pider 

.______    __   _______   _______ .______      
|   _  \  |  | |       \ |   ____||   _  \     
|  |_)  | |  | |  .--.  ||  |__   |  |_)  |    
|   ___/  |  | |  |  |  ||   __|  |      /     
|  |      |  | |  '--'  ||  |____ |  |\  \----.
| _|      |__| |_______/ |_______|| _| `._____|
Usage:
 ./pider [command]

Description:
 Project tools for pider

Available commands:
 help
 list
 crawl
 runspider
 rundigest
 checkurl
```

+ Spider

1. run a spider

```shell
# ./pider *.php(path of your spider instance class)
./pider examples/public/BasicSpider.php
```
+ Digest

1. run a digest

```shell
./pider --digest  *.php(path of your digest instance class)
```

### `piderd`
&ensp;&ensp;&ensp;&ensp; Command `pider` is available for distributed management.
