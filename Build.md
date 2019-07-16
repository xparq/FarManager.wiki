Build modes, via args to `build.bat` (I've only played with MSVC yet, not GCC):

- release build for 64-bit:

    ~~~~
    call build vc 64
    ~~~~

- debug 32-bit -- _but I'm no longer sure if setting DEBUG is really needed or not!_:

    ~~~~
    set DEBUG=1
    call build vc 32 debug
    ~~~~

I've only built FAR itself, not the plugins, `cd`-ing into the `far` dir. But be prepared, even that alone **consumes a stunning 1GB**, with the work files of both a debug and release build!

---------------
Tweaking `build.bat` to work in my "VS2019 shell":

On my local setup, the original build script failed, and I couldn't find docs about possible preconditions
(beyond the obvious ones of having VS or GCC/MinGW setup properly). So, for my own reference: I just had to skip the entire `vcvars` setup block, because a) the `vcvars.bat` scripts have already been called in the shell I'm in, but b) the build script failed to detect that. (Note: that additional `CL=` is just to undo my custom `/experimental` defaults for C++, which would mess up plain C compilations for CL):

    :set_vc
    :set_vcvars
    set CL=
    goto :EOF
