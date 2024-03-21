## Approach #1

Frontend of React.js using Essentia.js with ASP.NET backend to facilitate chord logic.

Reason for failure: passing audio processing from frontend to backend and back makes no sense.

## Approach #2

Use Essentia as a C++ shared object file from a ASP.NET project which is connected to a React.js frontend.

Reason for failure: Triple layered project added too much Dev-Ops up keep for small development team.

## Approach #3

Use Essentia as a C++ shared object file in a .NET MAUI project to combine to layers.

Reason for failure: Essentia is not easy to compile, especially for a cross platform app (MAUI). My only success has been for x86 Linux systems.

## Approach #4 (current)

Develop 2 projects:

- Fretty: A .NET MAUI app which reaches out to a server for audio processing.
- FrettysEssentia: A C++ server application which satisfies audio processing tasks from Fretty.