# Command Line

&ensp;&ensp;&ensp;&ensp; `pider` framework shipped with serveral commands for multiple purposes and each one accepts a different set of arguments and options.

### Using the `pider` tool

&ensp;&ensp;&ensp;&ensp; You can start by runing the `pider`  tool with no arguments and it will print some usage help and the available commands.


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
#### Get help usage

&ensp;&ensp;&ensp;&ensp; Once you don't know or remember the usage of a command. You can just run the command with the only `help` option to get the detail usage (`./pider list --help ` or `./pider crawl --help`).


```shell
root@41f16764df90 pider]# ./pider list --help
Description:
  list all availabe spiders

Usage:
  list

Options:
  -h, --help            Display this help message
  -q, --quiet           Do not output any message
  -V, --version         Display this application version
      --ansi            Force ANSI output
      --no-ansi         Disable ANSI output
  -n, --no-interaction  Do not ask any interactive question
  -v|vv|vvv, --verbose  Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
```

```shell
[root@41f16764df90 pider]# ./pider crawl  --help
Description:
  crawl urls supplied

Usage:
  crawl [options] [--] [<url>]

Arguments:
  url                        url to crawled

Options:
  -f, --file=FILE            file contains urls to be crawled
  -s, --spider[=SPIDER]      spider be appointed
  -t, --filetype[=FILETYPE]  filetype specified, defaults: txt
  -a, --attach[=ATTACH]      data will be attached to request,json format
  -l, --loglevel[=LOGLEVEL]  log which matches level option will output
  -h, --help                 Display this help message
  -q, --quiet                Do not output any message
  -V, --version              Display this application version
      --ansi                 Force ANSI output
      --no-ansi              Disable ANSI output
  -n, --no-interaction       Do not ask any interactive question
  -v|vv|vvv, --verbose       Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
```
