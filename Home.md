Documentation of the [TinySMB](https://github.com/pschatzmann/TinySMB) library. The generated [API documentation](https://pschatzmann.github.io/TinySMB/html/) (Doxygen) describes all classes.

- [Server](Server): features, file systems and an example.
  - [Connecting to the Server](Server-Connect): Windows, macOS and Linux, including mounting and troubleshooting.
  - [Server Configuration](Server-Configuration): users, guest access, shares, signing, limits and logging.
  - [Server File Systems](Server-File-Systems): the storage adapters, their limitations and how to write your own.
- [Client](Client): API, ESP32 `fs::FS` integration, configuration and an example.
- [Usage Notes](Usage-Notes): supported protocol features, security, performance and memory. Read this before using the library.
- [Running on the Desktop](Running-on-the-Desktop): CMake build with the Arduino Emulator, desktop examples and tests.
- [Testing Status](Testing-Status): what is tested, open tests and how to report results.
