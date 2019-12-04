# 1. Logging in

You connect to a server called `learning.seq.space` using the username and password provided.

 * See: [Connecting via SSH (how to)](Connect-via-SSH)
⚠️ Remember that you will not see the password as you type. If you fail logging in **as for help and do not try again**.

## Exploring around

Use `whoami` to check the username you are using in the remote server. Use `pwd` to check the full path of your current working directory, that when you log in will be your home.

Type `ls -l` to list the files present in your current directory. You can specify a different directory, for example `ls -l /etc`, and even use wildcards like `ls -l /etc/*.conf`. The last command will print only the files ending by _.conf_.

## Retrieve training files

From your home directory (⚠️ it's very important that you do this from there), retrieve the files bundled with this training website using the following command:

```
git clone https://github.com/telatin/learn_bash
```

Now create a directory called _course_ in your home. If you moved you can return to your home simply typing `cd`, without any other argument.

```
mkdir course
```

You can alternatively use the full path, like `mkdir ~/course` (knowing that ~ is the shortcut for your full path to your home)

## Walk around

First, let's move to the _course_ directory:

```
cd course
```

Now, we can list the files in the downloaded folder, using a relative path (remember that "." represents the current directory, while ".." represents the upper level directory):

```
ls -l ../learn_bash/
```

## Find

A powerful command is **find**, that will scan all files and directories present in a path, recursing within subdirectories.

To print all files present in our home:
```
find ~
```

To print all directories present in our ~/learn_bash directory:
```
find ~/learn_bash -type d
```

To print all files ending by "fna":
```
find ~/learn_bash -type f -name "*.fna"
```



 * See also: [More information on the filesystem](Filesystem)
 * See also: [First steps (extended)](Browsing-files)