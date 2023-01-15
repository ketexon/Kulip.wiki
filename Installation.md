# Installation

## Unity Package Manager UPM (Recommended)

(TBA when released)

## From Git

### Through Unity

1. In Unity, open `Window->Package Manager`
2. Click the plus icon in the top left corner, and click `Add package from git URL...`

![image](https://user-images.githubusercontent.com/29184562/212503361-36af3bf5-2a81-447f-baa9-943332238084.png)

3. Type in `https://github.com/ketexon/Kulip`

### Manually

Cloning the repo either into the `/Assets` or `/Packages` folder should also work. (Note, for the packages folder, it must be renamed to 

To clone and initialize via the command line:

```console
git clone https://github.com/ketexon/Kulip com.ketexon.kulip
cd com.ketexon.kulip
git submodule update --init --recursive
```