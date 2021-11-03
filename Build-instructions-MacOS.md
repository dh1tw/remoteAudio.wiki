# Build instructions for MacOS

1. Make sure, you have installed a recent [Go][1] version (>= 1.16). Although not strictly necessary anymore, it is still recommended to set the $GOPATH environment variable and add $GOPATH/bin to your $PATH environment path variable.  

If this is the first time you use go, you might want to append them to your bash profile (```$HOME/.profile```) so that the variables are set automatically. For example:

```bash

export GOPATH=$HOME/go
export PATH=$PATH:$GOPATH/bin

```

2. Install [homebrew][2] packages:

    ```bash

    $ brew update
    $ brew install pkg-config opus opusfile portaudio protobuf libsamplerate

    ```

3. Clone this repository including the submodules

    ```bash

    $ git clone --recurse-submodules https://github.com/dh1tw/remoteAudio.git

    ```

4. Change into the repository's directory

    ```bash

    $ cd remoteAudio

    ```

5. Download and install go dependencies

    ```bash

    $ make install-deps

    ```

6. Build remoteAudio

    ```bash

    $ make build

    ```

7. Optional: Install remoteAudio on your Systems

    ```bash

    $ make install

    ```

[1]:https://golang.org/dl
[2]:https://brew.sh