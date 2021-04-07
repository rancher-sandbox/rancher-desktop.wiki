* Get the VM from https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/

WSL2 should be installed and ready to run.

Prerequisites for building rd:

* Visual Studio 2019 (preinstalled in the VM))
  * Run the `Visual Studio Installer` application
  * Choose to `Modify` Visual Studio: ![screenshot](https://user-images.githubusercontent.com/3977982/113943580-db5c4a00-97b7-11eb-9ec3-7cc50771f0a2.png)
  * Under `Individual Components`, find and install `MSVC v141 - VS 2017 C++ x64/x86 build tools (v14.16)`: ![screenshot](https://user-images.githubusercontent.com/3977982/113943714-13638d00-97b8-11eb-8f52-998164a6545a.png)

* Git:

Go to https://git-scm.com/downloads and install

* Install `scoop` for a better package manager than `winget`. In PowerShell:

```
Set-ExecutionPolicy RemoteSigned -scope CurrentUser
iwr -useb get.scoop.sh | iex
scoop install nvm
```

Start a new PowerShell (speaking of, PowerShell ISE gives a better experience, but is slower to start up:

```
nvm install latest
```

I installed ActivePython 2 (not sure if python 3 is used but the node_modules
reference both `python` and `python2.7`, and who knows which version an unadorned python
is intended to reference?

From https://github.com/rancher-sandbox/rd/issues/15#issuecomment-810610372 :

```
• Visual Studio 2019 Community (the license should be okay, because RD is Apache 2.0, which is OSI-approved), with MSVC v141 - VS 2017 C++ x64/x86 build tools (v14.16)
• Python 2 (VS seems to be able to install one)
• GTK 2 (for canvas) — I used the bundle as instructed on the wiki.
• libjpeg-turbo, also for canvas.
• Build RD with set GYP_DEFINES="GTK_Root=C:/Path/To/GTK2" jpeg_root="C:/Path/to/libjpeg". Under cmd.exe, set takes the rest of the line, no need to worry about quoting.
• Manually run npm install nan@2.14.0 because nodejs/nan#892
```

With that, npm install will hopefully work. Not even trying to build yet.


Also, Jan's notes from https://github.com/jandubois/tinyk3s/releases/tag/v0.1 :

```
curl -sLO https://github.com/jandubois/tinyk3s/releases/download/v0.1/distro.tar
curl -sLO https://dl.k8s.io/release/v1.20.0/bin/windows/amd64/kubectl.exe
curl -sLO https://raw.githubusercontent.com/jandubois/tinyk3s/v0.1/get-k3s
```