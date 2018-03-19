## Synopsis

The `exif` gem cannot be installed on Windows without preparations, because it requires `libexif` library and there is no simple way to install `libexif` on Windows. This article gives a step-by-step guide to install `libexif` on Windows properly.

This solution has been tested on Windows 10 x64 and Ruby 2.4.3-2-x64 from [RubyInstaller](http://rubyinstaller.org).

## Steps

1. Download and install Ruby from [RubyInstaller](http://rubyinstaller.org).

2. Run:

```sh
ridk install
```

and press Enter.

3. Install MSYS2 (note the installation directory, `c:\msys64` by default).

4. Wait until `ridk` finishes installing and updating packages.

5. Go to the MSYS2 directory and run

```
C:\msys64>msys2_shell.cmd
```

6. Update all packages:

```sh
$ pacman -Syu
```

7. Find `libexif` package:

```sh
$ pacman -Ss libexif
```
This command will give you the exact name of the libexif package, for example, `mingw-w64-x86_64-libexif`.

8. Install `libexif`:

```sh
$ pacman -S mingw-w64-x86_64-libexif
```

9. Quit the MSYS2 console and install `exif` gem from Windows console:

```sh
C:\>gem install exif
```