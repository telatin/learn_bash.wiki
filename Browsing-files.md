## Listing files

The general syntax is: `ls [options] [files]`. Both the options and the files are optional, and files can be files of directories. Now we introduce some of the options:
Option 	Description
* `-a` 	Also show hidden files
* `-l` 	Long format, will show one file per line, with size, owner, date…
* `-h` 	Used with _-l_, will display file size in human readable format (e.g. 2.3Mb instead of 2298011 )
* `-d` 	Show directories as files, without listing their content

The options can be combined together, the following two commands are identical:

```
ls -l -h -a
ls -lha
```

If we want to list the files present at the root, we don't need to move there, but simply ask ls which path to scan for you:
```
ls /
```
Here another example:
```
ls /homes/qib/examples/
```
You can type as many paths (files or directories) as needed in a single ls command:
```
ls -l ~/.bashrc ~/.screenrc /homes/qib/examples/
```
