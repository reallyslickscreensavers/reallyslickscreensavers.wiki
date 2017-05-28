There are bits of `X Windowing System` (`X11`) code among the `rssavers` source code. 

However, the code in this project has never been fully converted to work as `*nix` screensavers. 

`Hyperspace` and `Microcosm` were actually written in `Linux` originally and then ported to `Windows`. This is because `gdb` and `ddd` tend to work much better than the `Visual Studio` debuggers and because `Microcosm` required much performance profiling with `gprof`, which cannot be done with the `Express Edition` of `Visual Studio`.  Perhaps the paid versions of `Visual Studio` have decent profilers.