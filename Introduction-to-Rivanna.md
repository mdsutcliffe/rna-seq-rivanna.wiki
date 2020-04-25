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

As a quick lesson, we will make a new folder and then go into that folder and create a new file

```bash
mkdir testfolder 
cd testfolder # "change directory
echo "Hello, world!" > testfile.txt
```

To log out of Rivanna, enter:

```bash
logout
```
***

### `/home` directory vs. `/scratch` directory

Rivanna has a `/home` directory that is meant for long-term storage, but only allows 50 GB per user. We will be doing most of our work in the `/scratch` directory, which allows up to 10 TB per user. The caveat is that storage is only guaranteed for 90 days, and files that aren't actively being accessed can be deleted after this time.