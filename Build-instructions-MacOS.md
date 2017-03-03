# Build instructions for MacOS Sierra

1. Make sure, you have installed the latest [Go][1] version and set the Go environment variables: 
    - $GOPATH
    - $PATH=$PATH:$GOPATH/bin

    If this is the first time you use go, you might want to add them to your bash profile (```$HOME/.profile```) so that the variables get set automatically. For example:

    ```bash

    export GOPATH=$HOME/go
    export PATH=$PATH:$GOPATH/bin

    ```

2. Install [homebrew][2] packages:

    ```bash

    $ brew update
    $ brew install pkg-config opus opusfile portaudio protobuf libsamplerate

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

6. Build remoteAudio

    ```bash

    $ make build

    ```

7. Install remoteAudio on your Systems

    ```bash

    $ make install

    ```

[1]:https://golang.org/dl
[2]:https://brew.sh