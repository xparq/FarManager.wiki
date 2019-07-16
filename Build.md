Tweaking `build.bat` to work in my "VS2019 shell":

On my local setup, the original build script failed, and I couldn't find docs about possible preconditions
(beyond the obvious ones of having VS or GCC/MinGW setup properly). So, for my own reference: I just had to skip the entire `vcvars` setup block, because a) the `vcvars.bat` scripts have already been called in the shell I'm in, but b) the build script failed to detect that. (Note: that additional `CL=` is just to undo my custom `/experimental` defaults for C++, which would mess up plain C compilations for CL):

    :set_vc
    :set_vcvars
    set CL=
    goto :EOF
