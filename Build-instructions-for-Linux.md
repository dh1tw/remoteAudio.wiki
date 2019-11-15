# Build instructions for Ubuntu >= 18.04 LTS

1. Make sure, you have installed the latest [Go][1] version (>= 1.13) and set the Go environment variables: 
    - $GOPATH
    - $PATH=$PATH:$GOPATH/bin:/usr/local/go/bin

    If this is the first time you use go, you might want to add them to your bash profile (```$HOME/.profile```) so that the variables get set automatically. For example:

    ```bash

    export GOPATH=$HOME/go
    export PATH=$PATH:$GOPATH/bin:/usr/local/go/bin

    ```

2. Install apt packages:

    ```bash

    $ sudo apt install -y git autoconf automake libtool build-essential pkg-config
    $ sudo apt install -y libsamplerate0 libsamplerate0-dev libopusfile-dev libopus-dev libportaudio2 portaudio19-dev

    ```

3. Download this repository

    ```bash

    $ go get -d github.com/dh1tw/remoteAudio

    ```

4. Change into the repository's directory

    ```bash

    $ cd $GOPATH/src/github.com/dh1tw/remoteAudio

    ```

4. Download and install go dependencies

    ```bash

    $ make install-deps

    ```

5. Install the latest [Protocol buffers compiler][2] (>=3.0)

    The installation & compilation of the protobuf compiler might take some time, depending on the available CPU power.

    ```bash

    $ ./ci/install-protobuf.sh
    $ source $HOME/protobuf/bin/protobufrc

    ```

6. Build remoteAudio

    ```bash

    $ make build

    ```

7. Install remoteAudio on your Systems

    ```bash

    $ make install

    ```

[1]:https://golang.org/dl
[2]:https://github.com/google/protobuf/releases