One way to write scripts is to open a text editor on your computer (e.g. TextEdit), write your script, and then secure copy the file up to Rivanna. This is inefficient for developing, because every change you make to the script requires you to log out of Rivanna, re-upload the file, and log back in. A better way to do this is to use [vim](https://en.wikipedia.org/wiki/Vim_(text_editor)), which is already built in to Rivanna.

We're going to first make an empty file using the `touch` command, that we will then edit using vim.

```bash
touch myscript.sh
vim myscript.sh
```

Now, vim will open the file, and you can begin writing your script. Before typing anything, you must hit the "i" key (for **I**nsert). Now, all scripts must start with a "shebang", which is `#!/bin/bash` here. We can type something like the following:

```bash
#!/bin/bash

# Print "Hello, world!"
echo Hello, world!
```

When you are done typing your script, press the ESC character. To save the file, type `:wq`, which will **w**rite the file, and then **q**uit the program.

Lastly, we have to make our script executable, so type the following:

```bash
chmod u+x myscript.sh
```

Finally, you can run the script, and it should print the sentence that we wrote.

```bash
./myscript.sh
```

This is a very basic introduction, because there are a lot of beginner-friendly webpages about shell scripting and vim.
