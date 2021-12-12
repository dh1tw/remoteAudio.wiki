1. Make sure, you have installed a recent [Go version](https://go.dev/dl/) (>= 1.16).

2. Make sure, you have installed [Docker Desktop](https://www.docker.com/products/docker-desktop) and activated [WSL2](https://docs.docker.com/desktop/windows/wsl/).

3. Open a Powershell and clone the repository

```
$ git clone https://github.com/dh1tw/remoteAudio.git

```

4. Change into the `remoteAudio` directory

```
$ cd remoteAudio
```

5. Call the [docker based cross-compilation chain](https://github.com/dh1tw/remoteAudio-xcompile):

```
$ 
$ docker run --rm -v ${pwd}:/usr/src/myapp -w /usr/src/myapp dh1tw/remoteaudio-xcompile:windows-amd64 /bin/sh -c 'make dist && /scripts/getlibs.sh .'
```

The command above will mount your local directory (with the remoteAudio source code) into the docker container. The example above generates with `make dist` distributable executable. You could also generate the uncompressed binary with ELF tables by replacing `make dist` with `make`. The `getlibs.sh` script will copy the needed shared libraries (*.DLL)s into the local directory.