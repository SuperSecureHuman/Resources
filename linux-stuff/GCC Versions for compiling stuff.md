# Gcc version changing

In case you use some premade script to compile something and dont find a easy way to change your GCC version, (or any package version) do the following.


## Check ur current path order.

```bash
echo $PATH | tr ':' '\n'

/home/venom/mambaforge/bin
/home/venom/mambaforge/condabin
/home/venom/.nvm/versions/node/v18.17.1/bin
/usr/local/cuda/bin
/usr/local/bin
/usr/bin
/bin
/usr/local/sbin
/home/venom/bin
/usr/lib/jvm/default/bin
/usr/bin/site_perl
/usr/bin/vendor_perl
/usr/bin/core_perl
/home/venom/.local/share/JetBrains/Toolbox/scripts
/home/venom/.npm-packages/bin
```

Here note down the top most folder that you have access too

## Create symlink of the file u want in the top most folder

Now, in the top most folder, create the symlink of the package you need. In my case, I want to use gcc-11 instead of already available gcc (which is version 12)

```bash
sudo ln -s $(which gcc-11) /home/venom/mambaforge/bin/gcc
sudo ln -s $(which g++-11) /home/venom/mambaforge/bin/g++
sudo ln -s $(which c++-11) /home/venom/mambaforge/bin/c++
sudo ln -s $(which cc-11) /home/venom/mambaforge/bin/cc
```

Now  rehash gcc to remove the old, remembered gcc location

```bash
hash -r
```
Then reopen the terminal. You will find the gcc version is different now. You can confirm with `which` command

## Reverting back

```bash
sudo rm /home/venom/mambaforge/bin/gcc /home/venom/mambaforge/bin/g++ /home/venom/mambaforge/bin/c++ /home/venom/mambaforge/bin/cc
hash -r
```


## Note

You can even create a folder exclusive to these stuff, and always have it in the top.

