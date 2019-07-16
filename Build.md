Build modes, via args to `build.bat` (I've only played with MSVC yet, not GCC), for example:

- release build for 64-bit:

    ~~~~
    build vc 64
    ~~~~

- debug 32-bit

    ~~~~
    build vc 32 debug
    ~~~~

I've only built FAR itself, not the plugins, running `build` from the `far` dir. Be prepared, even that alone **consumes a stunning 1GB** with all the work files of both a debug and release build! A full debug build takes ~5 minutes on my old Lenovo T400 laptop, after a fresh git pull, totally acceptable. Note, though, that in the release build, the linker appears to be stuck "Generating code" -- but eventually finishes, it just takes another 2 minutes...

---------------
Tweaking `build.bat` to work in my "VS2019 shell":

On my local setup, the original build script failed, and I couldn't find docs about possible preconditions
(beyond the obvious ones of having VS or GCC/MinGW setup properly). So, for my own reference: I just had to skip the entire `vcvars` setup block, because a) the `vcvars.bat` scripts have already been called in the shell I'm in, but b) the build script failed to detect that. (Note: that additional `CL=` is just to undo my custom `/experimental` defaults for C++, which would mess up plain C compilations for CL):

    :set_vc
    :set_vcvars
    set CL=
    goto :EOF
