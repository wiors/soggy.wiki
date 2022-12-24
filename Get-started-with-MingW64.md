In this manual, compilation with MingW64 will be described in detail.

# Preparing

We download the installer from the [MSYS2](https://www.msys2.org/) site, there will be no detailed description of the installation, since everything is already described in detail on the site, the only remark: at the end, uncheck the "Run MSYS2 now" item, since the UCRT64 console will open, which we do not need.

# Setting up the environment

Open the Start menu, and in the MSYS2 folder, select MSYS2 MINGW64.

Next, we need to update the packages. This is done with `pacman -Syu`.

During the upgrade process, you will be prompted to close the terminal for the upgrade, agree to this proposal, then re-open MINGW64 and re-enter the pacman -Syu command to continue the update.

After the update, you can start installing dependencies and downloading sources.

This can be done with the following command: `pacman -S ${MINGW_PACKAGE_PREFIX}-{toolchain,cmake,protobuf,lua} make ninja git`

After the installation is complete, you can download the source codes for the build. You can always download the latest version of the source codes here: https://github.com/LDAsuku/soggy

The following command is used to download the source code: `git clone https://github.com/LDAsuku/soggy`

# Building

After you have finished all the preparations, you can start building the application.

To do this, go to the folder with the source code, and enter the following command, which create some necessary for build files: `cmake -B build -G "Unix Makefiles"`

Next, enter the following command: `cmake --build build -j8` _(on weak computers, this may take a long time, so be patient)_.

At the end of the build, move the soggy.cfg file to the ~/soggy/build/ folder, as well as the resources necessary for work, you can download them on [Codeberg](https://codeberg.org/LDA_suku/soggy_resources) or [Github](https://github.com/360NENZ/soggy_resources).

Next, you need to download mitmdump, which will redirect requests to a locally running server. You can download here: [soggy_proxy.zip](https://github.com/wiors/soggy/files/10298285/soggy_proxy.zip)

Unzip the files to any convenient location.

# Starting

Now that everything is ready, you can run the application. This is done by the following command in the MINGW64 terminal: `./soggy.exe`.

After that, we run the previously unpacked request redirection script, for this we run the proxy.bat file from the soggy_proxy.zip archive.

Also, you need to set the system proxy server at the following address: `127.0.0.1:8080`, in Windows 10 this is done as follows: Start > Settings > Network & Internet > Proxy > Manual proxy setup.

Now you can run the CBT1 Client. If you get an error on the loading screen after tapping Tap to begin, just set the system language to English.

All credits to code and resources to [LDAsuku](https://github.com/LDAsuku) and [360NENZ](https://github.com/360NENZ).