This tutorial is currently geared towards Mac users. The Research Computing Services website has information to get started on Windows computers. Once you're on Rivanna, everything should be the same.

To log into Rivanna, you first need to be connected to UVa's network. If you are not on Grounds, use the UVA Anywhere VPN. Now, open Terminal and enter:

```bash
ssh computingID@rivanna.hpc.virginia.edu
```
`ssh` = "secure shell". It is a way to securely connect to the University's supercomputer.

Next, enter your ESERVICES password. The password won't appear on the screen. After logging in, you should be in  your directory that you can use for your files. To see what this folder is, enter:

```bash
pwd
```
`pwd` = "print working directory"

It is probably `/home/computingID`

Now, we want to see what files and folder (if any) exist in your current directory. To do this, enter:

```bash
ls
```
`ls` = "list"