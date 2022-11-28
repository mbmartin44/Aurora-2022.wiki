This is the wiki page for information & instructions for seizure detection development. 

## External Libraries
The L1D2 currently includes only one dependency:

[MathNet.Numerics](https://numerics.mathdotnet.com/) - A library for efficient filtering, statistical analysis, Fourier transforms, etc.


## How External Libraries are Linked

### External libraries are currently integrated with the Unity project with the following steps:

1.) The external library can be linked with the subsystem vcproj that requires it by adding the library as a reference to the NuGet package in VS2019, or the dll can be referenced. 

2.) A post-build script must be added for copying the required source files into the assets folder of Unity. 



## Largest Lyapunov Algorithm

* The L1D2 subsystem currently employs the Rosenstein algorithm from the Tisean library, rewritten in C# by hand. More details can be found at:
[Tisean Information](https://www.pks.mpg.de/tisean/Tisean_3.0.1/index.html)

* The link to the C code from which the algorithm was rewritten can be found at:
[Tisean Github](https://github.com/gazeek/Tisean/tree/master/source_c)
