Here you can find instructions on how to install `google-drive-ocamlfuse`. You can choose one of the following methods.

## Installing the binaries

I've uploaded 2 binary packages that target the distributions I've installed on my machine: Ubuntu 12.04 64-bit, and Ubuntu 12.10 32-bit (VirtualBox image).

### Prerequisites

### Ubuntu 12.04 64-bit

### Ubuntu 12.10 32-bit

## Installing from source

If you are using a different distribution or you want to build the package from source, you may want to use one of the supported OCaml package managers: OPAM or odb.

### Installing with OPAM

1. Install `OPAM` (http://opam.ocamlpro.com/doc/Quick_Install.html). Note that on Ubuntu 12.10 I've had to install `m4` to compile OPAM from source
2. This project use some C libraries: `curl`, `fuse`, and `sqlite3`. These dependencies are not managed by OPAM, so you have to install them in order to compile. If you are using a .deb based distribution, you can install the libraries with this command:

        $ sudo apt-get install libcurl4-gnutls-dev libfuse-dev libsqlite3-dev

3. Update OPAM

        $ opam update

4. Install `google-drive-ocamlfuse`

        $ opam install google-drive-ocamlfuse

### Installing with odb

1. Install `odb` (https://github.com/thelema/odb/blob/master/README.md)
2. Install the C library dependencies. If you are using a .deb based distribution, you can install the libraries with this command:

        $ sudo apt-get install libcurl4-gnutls-dev libfuse-dev libsqlite3-dev camlidl

3. Install `google-drive-ocamlfuse`

        $ ocaml odb.ml --unstable google-drive-ocamlfuse
