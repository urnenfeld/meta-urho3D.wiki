# Introduction

UrhoBox is the product resulting of meta-urho3d. The aim of UrhoBox is building a gamming system optimized for open source game enigne Urho3D, based on existing hardware.

[![ko-fi](https://www.ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/E1E71WXFD)

## Releases & Plans

Codename | Yocto Version | Engine Version | HW Supported | Status
-------- | ------------- | -------------- | ------------ | ------
Hernan    | thud(2.6)    | [7918220872b2](https://github.com/urho3d/Urho3D/commit/f1ca13db22e79d94003a11665ec27918220872b2) | raspberrypi0-wifi | Developing

# Development

## Setting build system

As described in the table below, each Urhobox build is based on a given yocto version and on a given point of the urho3d engine. The yocto version is a important part of the building process and will referred as _${yocto}_. For example if you want to build **hernan** version you need to get replace any reference of _${yocto}_ to _thud_

This is a list of the of the [Recommended Distributions](https://www.yoctoproject.org/docs/2.6/mega-manual/mega-manual.html#detailed-supported-distros) to perform the build. At least the build has been tested on these distributions.

Ensure you have the [Required packages](https://www.yoctoproject.org/docs/2.6/mega-manual/mega-manual.html#required-packages-for-the-build-host) or you can go ahead installing

### Getting the required layers

Place yourself in your desired directory to hold the build. Create a folder called "sources" where the layers, including the one which is hosted in this repo, are going to live.

`$ mkdir sources`

`$ cd sources`

Now it is time to clone the layers:

Yocto bitbake, openembedded ecosystem:

`$ git clone https://git.yoctoproject.org/git/poky -b ${yocto}`

UrhoBox:

`$ git clone https://github.com/urnenfeld/meta-urho3D -b ${yocto}`

And finally we need what is called a MACHINE/BSP layer. This layer is the one which is going to adapt all the system to a given HW. 

At the moment of this writting only Raspberry Pi are supported:

`$ git clone https://git.yoctoproject.org/git/meta-raspberrypi -b ${yocto}`

### Creating the build

At this point you should have in your _sources_ directory a set of folders poky meta-urho3d and meta-raspberrypi.
Go one folder back, and we will create our build folder.

`$ cd ..`

`$ source sources/poky/oe-init-build-env my-urhobox-r0w-build`

After running this you should be located in my-urhobox-r0w-build located at the same level as _sources_.
We will reference this folder as your build folder from now on. Note this shell has the environment set, you would only be allowed to build within this shell. If you close or reboot the system repeat this instruction in the same folder you were.

### Configuring the build

You could start building things, but before it is required to configure the build.
* First is incorporating the layers we require.

From your build folder edit `conf/bblayers.conf`
You should be able to see that some layers inside poky are listed, but you should incorporate the meta-urho3d layer as well as the MACHINE/BSP layer.

* Configuring the build.
There are many topics which are configured here. But we are going to deal in this section only with the essential ones:

From your build folder edit `conf/local.conf`

Locate the variable MACHINE, and make sure it contains the **HW supported** that you want to build for. Check the **Releases & Plans** table for the correct identifier.

Raspberry Pi related build will need this definition(end of file is ok):

`MACHINE_FEATURES += "vc4graphics"`

### Tunning the system

You are good to go if you have plenty of hard disk space (could go up to 100GB) a fast network/system and plenty of time. However the following steps are recommended:

From your build folder edit `conf/local.conf`:

All the elements fetched in the build process could be shared among different builds. This could be achieved by modifying the DL_DIR variable:

`DL_DIR ?= "${TOPDIR}/../downloads"`

The following lines will save space in your HD:

`RM_OLD_IMAGE = "1"`

`IMAGE_FSTYPES_remove = "tar.bz2"`

`IMAGE_FSTYPES_remove = "ext3"`

`INHERIT += "rm_work"`

`RM_WORK_EXCLUDE += "urho3d core-image-urho3d thefin urho3d-project-template urhobox"`

Follow this link to have a [technical explanation](https://stackoverflow.com/a/45650135/3794981) and the reasoning... a like in the answer would be appreciated :).

### Creating a UrhoBox image

If everything went fine you should be able to:

`$ bitbake urhobox`

and after 2-6 hours, you will have the urhobox*.rpi-sdimg file in tmp/deploy/images/raspberrypi0-wifi from your build folder.

> There is a known problem with thefin. If it did not built at first stage just make.
> `bitbake thefin -c cleanall -f`
> and repeat previous step

### Creating a Game for UrhoBox

Ongoing...

