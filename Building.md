To build GEL5-SDL2, you need the following libraries:

* SDL2 (Cross Platform Graphics/Hardware Abstraction)
* v8 (JavaScript Engine)

# Building SDL2
SDL uses Mercurial, not GIT.

```sh
cd Work   # Or wherever you like to build things
hg clone https://hg.libsdl.org/SDL
cd SDL
./configure
make -j 4    # 4 threads
sudo make install
```

# Building v8
### Fetching The Tools
V8 uses a custom toolchain known as [Depot-Tools](http://www.chromium.org/developers/how-tos/install-depot-tools).

```sh
cd ~   # Assuming you want it in your home folder
git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
```

While you're building v8, you will want to add Depot-Tools to your path. You can do this temporarily as follows:

```sh
cd ~   # Assuming depot-tools are in your home folder
export PATH=`pwd`/depot_tools:"$PATH"
```

### Fetching the Code
With Depot-Tools installed, you can checkout the source by doing the following (**NOTE:** This will take a while).

```sh
cd Work    # Or wherever you like to put repos
fetch v8
```

This creates a v8 folder with everything you need in it.

You should now do this:

```sh
cd Work/v8
git pull origin
gclient sync
```
Any time you want to update v8, you should repeat the above.

v8 gets **A LOT** of updates. To keep things simple, we should use the current stable version of v8. Tracking this can be a bit of a pain, so the easy way to know the current stable version number is by checking OmahaProxy, and looking for the major version tagged "stable".

https://omahaproxy.appspot.com/

At the time of this writing, that's version `55`.

To checkout that version, do the following.

```sh
cd Work/v8
git checkout -b 5.5 -t branch-heads/5.5
```

Notice that the `55` becomes `5.5`.

### Building
This process is a bit ridiculous, and may take you an hour.

To build the dependencies:

```sh
cd Work/v8
tools/dev/v8gen.py x64.release
ninja -C out.gn/x64.release
```

To build the libraries:

```sh
cd Work/v8
make x64.release
```

