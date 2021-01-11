To extract the code use the `git clone https://github.com/pitjup/a1epg`. 

To add new files use `git add .`

To add the files to the local repository use `git commit -m "Comment"`

To push the files to the online repository use `git push https://github.com/pitjup/a1epg main`

# Man pages
In case you want to change the source file for one of the `man` pages, you can use the following command to preview the man page:

`groff -Tascii -man tv_grab_at_a1.1 | more`

# Packages
## Debian
#### Creating the installation package
To create the installation package use the following command `dpkg-buildpackage -us -uc` from within the `a1epg` directory.


`


