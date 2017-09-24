## First Time Access To IBMi
1. putty \<user\>@magic.magic-ug.org
2. \<password\>
3. echo 'exec /Qopensys/QIBM/ProdData/OPS/tools/bin/bash' > .profile
4. echo 'export PS1="\v:\h@\w> \\[$(tput sgr0)\\]"' > .bashrc
5. exit

## Second Time Access To IBMi
1. putty \<user\>@magic.magic-ug.org
2. \<password\>

## Basic BASH commands
* ls -al (dir)
* echo 'this is my text' > file1.txt // create a new file
* echo 'this is line 2' >> file1.txt // append this to the file

## Editing files
* vi \<filename\>
* [[vi|more information on vi]] 