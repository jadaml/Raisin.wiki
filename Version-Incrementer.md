Version incrementer is a tool planned to be initially used with the source code of Raisin.
For greater flexibility, it is designed to be an executable rather than a script file, so Windows user can also compile it on-demand, however it is only needed for developers.

The reason on this decision is that Raisin is planned to be pre-compiled for Windows with the Visual C++ compiler, rather than with either MinGW or Cygwin, and with this minimizing the redistributed DLL files.
The tool is part of the Raisin source base for now, and only used for compilation.