Here's some basic instructions on compiling SNES9x GX. You don't need to be a programmer to follow these instructions but you should have some basic computer know-how. There's a few reasons you might want to do this:

  1. To use the latest version of the emulator (note that beta versions may be unstable)
  1. To access roms/saves from Windows File Sharing (SMB), without needing an SD card - just edit s9xconfig.cpp
  1. To make your own custom changes

# Instructions #

  1. Use the devkitPro installer to get started, install devkitPPC (Wii/GameCube)
  1. Update using Pacman
     `pacman -Syu`
  1. Install portlibs (dependencies) using devkitPro Pacman
     `pacman -S ppc-bzip2 ppc-freetype ppc-libjpeg-turbo ppc-libogg ppc-libpng ppc-libvorbisidec ppc-mpg123 ppc-mxml ppc-pkg-config ppc-zlib`
  1. Setup libogc2 with the instructions here: https://github.com/extremscorner/libogc2
  1. Replace libfreetype with an older version. The most current version isn't stable.
     Files: https://github.com/dborth/snes9xgx/tree/master/buildtools
     Copy to (example): C:\devkitPro\portlibs\ppc\lib
  1. Use the git command line or your favorite IDE to checkout the code. Eclipse is a good free option - https://eclipseide.org/
  1. Run 'make' from the command line from within the project directory to build
  1. A dol will be written to the executables directory

Helpful Links:

* devkitPro Getting Started guide - https://devkitpro.org/wiki/Getting_Started
* devkitPro updater - https://github.com/devkitPro/installer/releases
* devkitPro Pacman - https://devkitpro.org/wiki/devkitPro_pacman
* libogc2 - https://github.com/extremscorner/libogc2