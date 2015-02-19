Welcome to the linux wiki!

## Building Kernel Gumstix COM 

Copy Kernel configuration file for your COM from [Gumstix Yocto Project Meta-Gumstix repository](https://github.com/gumstix/meta-gumstix/tree/dylan/recipes-kernel/linux) into your Kernel directory and name it `.config`. 

For example, Kernel 3.5 configuration for Overo is [here](https://github.com/gumstix/meta-gumstix/tree/dylan/recipes-kernel/linux/linux-gumstix-3.5/overo). 

Then build with the following:

```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- LOADADDR=0x82000000 uImage
```

## For More Information on the Gumstix Yocto Project
Please visit [the Gumstix Yocto Project Wiki](https://github.com/gumstix/Gumstix-YoctoProject-Repo/wiki)