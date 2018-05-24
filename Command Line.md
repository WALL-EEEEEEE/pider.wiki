# Command Line

&ensp;&ensp;&ensp;&ensp; `Command Line` in `Pider` is still very crude. And it still has a long way to go.

<span>All command line tools are available in `src/bin` floder. To use it conviently, you can link them to your project root.(`ln -sf src/bin ./`)</span>

```shell

ls -la src\bin

total 16
drwxrwxrwx  2 root root 4096 Apr 19 11:47 .
drwxrwxrwx 18 root root 4096 May 11 06:42 ..
-rwxrwxrwx  1 root root 1334 Apr 19 11:49 pider
-rwxrwxrwx  1 root root   80 Apr 19 11:41 piderd
```

### +  pider
&ensp;&ensp;&ensp;&ensp; `pider` command under `src/bin` is used to manage and run `Spider`(for data-crawle) or `Digest` (for data-process).

```shell
./pider

pider [option] [classname]
   Run a pider...
   [option]
      --digest  digest-name run a data process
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

### +  piderd
&ensp;&ensp;&ensp;&ensp; Command `pider` is available for distributed management.
