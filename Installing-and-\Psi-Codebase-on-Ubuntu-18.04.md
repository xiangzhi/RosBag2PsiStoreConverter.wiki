
# Installing the Prerequisites
1. Install .NET Core
    * Follow the instructions here: https://docs.microsoft.com/en-us/dotnet/core/install/linux-package-manager-ubuntu-1804
    * Make sure to install the 2.2 version instead of the 3.X version, as some of Psi packages still use 2.2
        * Instead of `sudo apt install dotnet-sdk-3.0`, use `sudo apt install dotnet-sdk-2.2`
    * To check if you install `dotnet` correctly, run `dotnet --info` in your terminal. You should see lists of information such as Runtime Environment and SDK Versions.
2. Install Mono
    * Follow the instructions here: https://www.mono-project.com/download/stable/#download-lin

## Building Codebase
1. Clone the github repo and navigate there
    * `git clone https://github.com/microsoft/psi && cd psi`
2. Run the build script
    * `./build.sh`

## Troubleshoot
* If you get the following error:
    * `IL/MemoryAccess.il (16, 0): error : irrecoverable synatx error`. This might be caused by the dotnet-sdk being installed after mono-devel. The problem might go away after reinstalling mono-devel.


 
