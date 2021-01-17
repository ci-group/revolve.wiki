Gazebo is the backbone of Revolve kit.
The current version of Gazebo that we support is Gazebo 9.
Here we explain the installation instructions for Ubuntu and Mac OS X.

[ **[Ubuntu][instructions-ubuntu]** .  **[Fedora][instructions-fedora]** . **[Mac OS X][instructions-mac]** ]

# Install Gazebo on Ubuntu

1. Make sure you have removed the Ubuntu pre-compiled binaries before installing from source:

    ```bash
    sudo apt-get remove '.*gazebo.*' \
                        '.*sdformat.*' \
                        '.*ignition-math.*' \
                        '.*ignition-msgs.*' \
                        '.*ignition-transport.*'
    ```

2. Install [OSRF](https://www.openrobotics.org/) simulation dependancies:
    ```bash
    sudo apt-get install libignition-cmake-dev \
                         libignition-common-dev \
                         libignition-math4-dev \
                         libignition-msgs-dev \
                         libignition-common-dev \
                         libignition-transport4-dev \
                         libsdformat6-dev \
                         libsimbody-dev
    ```

3. Install Gazebo on your machine:
    ```bash
    sudo apt-get install libgazebo9-dev gazebo9
    ```

4. Test if the installation was successful. You can do this in two ways.
  * First, if you run `gzserver` in verbose mode:
    ```bash
    gzserver --verbose
    ```
    The result of this command should be:
    ```bash
    Gazebo multi-robot simulator, version 9.6.0
    Copyright (C) 2012-2015 Open Source Robotics Foundation.
    Released under the Apache 2 License.
    http://gazebosim.org
    
    [Msg] Waiting for master.
    [Msg] Connected to gazebo master @ http://127.0.0.1:11345
    [Msg] Publicized address: 192.168.1.72
    ```
    When an [Err] Error in REST message appears, update the server url in the `~/.ignition/fuel/config.yaml` file from "https://api.ignitionfuel.org" to "https://api.ignitionrobotics.org"
  * Second, if `gzserver` works as expected you can run `gazebo`:
    ```bash
    gazebo
    ```

    Note for VMWare:
    ```bash
    export SVGA_VGPU10=0
    echo "export SVGA_VGPU10=0" >> ~/.profile
    ```

    The result of this command should be:
    ![](images/gazebo9-start.png?raw=true)

   
---
*See next: [Installation instructions for Revolve][revolve-linux-instructions]*

---

# Install Gazebo on Fedora

TODO

# Install Gazebo on Mac OS X

In a clean Mac OS X installation you can install pre-compiled versions of all dependencies:

1. If not already available, install [Homebrew](https://brew.sh/):
    ```bash
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    ```

2. Install [XQuartz](https://www.xquartz.org/), which provides X11 support and is required by Gazebo and OGRE.

3. For **10.8** and earlier, install [Xcode command-line tools](https://stackoverflow.com/questions/9329243/xcode-install-command-line-tools) by downloading them from Apple. For **10.9** and later, the system should prompt you to install them when you install Homebrew in step 1, otherwise install it with:
    ```bash
    xcode-select --install
    ```
4. Install [OSRF](https://www.openrobotics.org/) simulation dependancies:
    ```bash
    brew tap osrf/simulation
    brew install ignition-cmake0 \
                 ignition-common1 \
                 ignition-math4 \
                 ignition-msgs1 \
                 ignition-tools \
                 ignition-transport4 \
                 sdformat6 \
                 simbody
    ```


5. Install Gazebo on your machine:
    ```bash
    brew install gazebo9 
    ```
   When the library libBulletSoftBody can not be found, then use:
   ```bash
   brew install gazebo9 --build-from-source
   ```
   and check if the right version is installed
    ```bash
    gazebo --version
    ```
    The result of this command should be:
    ```bash
    Gazebo multi-robot simulator, version 9.6.0
    Copyright (C) 2012 Open Source Robotics Foundation.
    Released under the Apache 2 License.
    http://gazebosim.org
    ```
    
    For the newest version of MacOS 11 we recommend installing gazebo 11 instead, but if you are on the latest update 11.1, you need to create an symlink due to a broken gazebo build. 
    ```bash
    ln -s /Library/Developer/CommandLineTools/SDKs/MacOSX11.1.sdk/ /Library/Developer/CommandLineTools/SDKs/MacOSX11.0.sdk
    ```

5. Test if the installation was successful. You can do this in two ways.
  * First, if you run `gzserver` in verbose mode:
    ```bash
    gzserver --verbose
    ```
    The result of this command should be:
    ```bash
    Gazebo multi-robot simulator, version 9.6.0
    Copyright (C) 2012-2015 Open Source Robotics Foundation.
    Released under the Apache 2 License.
    http://gazebosim.org

    [Msg] Waiting for master.
    [Msg] Connected to gazebo master @ http://127.0.0.1:11345
    [Msg] Publicized address: 192.168.1.72
    ```
    When an [Err] Error in REST message appears, update the server url in the `~/.ignition/fuel/config.yaml` file from "https://api.ignitionfuel.org" to "https://api.ignitionrobotics.org"
  * Second, if `gzserver` works as expected you can run `gazebo`:
    ```bash
    gazebo
    ```
    The result of this command should be:
    ![](images/gazebo9-start.png?raw=true)

---
*See next: [Installation instructions for Revolve][revolve-linux-instructions]*

---

[instructions-ubuntu]: #install-gazebo-on-ubuntu
[instructions-fedora]: #install-gazebo-on-fedora
[instructions-mac]: #install-gazebo-on-mac-os-x

[revolve-linux-instructions]: ./Installation-Instructions-for-Revolve