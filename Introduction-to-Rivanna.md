This tutorial is currently geared towards Mac users. The Research Computing Services website has information to get started on Windows computers. Once you're on Rivanna, everything should be the same.

To log into Rivanna, you first need to be connected to UVa's network. If you are not on Grounds, use the UVA Anywhere VPN. Now, open Terminal and enter (being sure to replace my computing ID with your own):
```bash
ssh mds5cg@rivanna.hpc.virginia.edu
```
`ssh` = "secure shell". It is a way to securely connect to the University's supercomputer.
Next, enter your ESERVICES password. The password won't appear on the screen. After logging in, you should be in  your directory that you can use for your files. To see what this folder is, enter:
```bash
pwd
```
`pwd` = "print working directory"
It is probably `/home/mds5cg`
Now, we want to see what files and folder (if any) exist in your current directory. To do this, enter:
```bash
ls
```
`ls` = "list"
As a quick lesson, we will make a new folder and then go into that folder and create a new file
```bash
# Make a new directory (folder)
mkdir testfolder 
# Change your directory (go into that folder)
cd testfolder
```
The `#` lines are comments that won't be interpreted by UNIX. Our next step is to create a new file. Let's make a simple text file. First, enter the following command
```bash
echo "Hello, world!"
```
Note that it simply prints out the text. What if we want to put this text into a file? We can do that by redirecting the output from the console and to a file. We will do that using the `>` command.
```bash
echo "Hello, world!" > testfile.txt
```
To confirm that we have correctly saved that file, we can print out its contents
```bash
cat testfile.txt
```
`cat` = "concatenate", but it works fine for our purposes here. We will use this command again at a later time.
To log out of Rivanna, enter:
```bash
logout
```
***

### `/home` directory vs. `/scratch` directory

Rivanna has a `/home` directory that is meant for long-term storage, but only allows 50 GB per user. We will be doing most of our work in the `/scratch` directory, which allows up to 10 TB per user. The caveat is that storage is only guaranteed for 90 days, and files that aren't actively being accessed can be deleted after this time.

Your home directory is `/home/computingID` and your scratch directory is `/scratch/computingID`