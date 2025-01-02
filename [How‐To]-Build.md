### Init. System
```bash
sudo apt install -y bc bison build-essential ccache curl flex g++-multilib gcc-multilib git git-lfs gnupg gperf imagemagick lib32readline-dev lib32z1-dev libelf-dev liblz4-tool libsdl1.2-dev libssl-dev libxml2 libxml2-utils lzop pngcrush rsync schedtool squashfs-tools xsltproc zip zlib1g-dev libncurses-dev
```

### Clone Kernel Source
```bash
git clone --recurse-submodules https://github.com/P1N2O/delta_kernel_xiaomi_sm8250.git
```

### Build Kernel
```bash
./build.sh --device=alioth
```
`--device` argument accepts 'alioth' or 'apollo'
`--clean` optional argument to clean `out` dir before compiling
The build script automatically downloads clang is not found on the system and compiles the kernel.

On successful build, a flashable zip is generated in the kernel root dir.