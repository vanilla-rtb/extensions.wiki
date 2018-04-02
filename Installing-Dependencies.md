## Linux 
-----------------------------------------------------------------------------------------------------
### Go 1.9 ( Linux)
```bash
$ sudo add-apt-repository ppa:gophers/archive
$ sudo apt-get update
$ sudo apt-get install golang-1.9-go
$ sudo ln -s -f /usr/lib/go-1.9/bin/go /usr/bin/go
$ sudo ln -s -f /usr/lib/go-1.9/bin/gofmt /usr/bin/gofmt
```

### npm/node.js installation(Linux)
```bash
sudo apt-get remove nodejs ^node-* nodejs-*
sudo apt-get autoremove
sudo apt-get clean
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt-get install nodejs
```
Then :
```bash
curl https://raw.githubusercontent.com/creationix/nvm/v0.33.2/install.sh | sh
```
After this, open a new terminal and check the npm version:
```bash
npm --version
```

### CMAKE ( Linux )
purge your old cmake by following command 
```bash
sudo apt-get purge cmake
```

Download latest cmake 
```bash
mkdir cmake
wget --no-check-certificate --quiet -O - https://cmake.org/files/v3.8/cmake-3.8.0.tar.gz | tar --strip-components=1 -xz -C cmake
cd cmake
./bootstrap --prefix=/usr
sudo make -j4 install

```

## For Mac OS

### Install Homebrew if you don't have it already installed
```bash
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)
``` 
### Then run below commands to install latest cmake and boost
```bash
brew doctor
brew install cmake
brew install boost
```

### npm/node.js installation(OSX HomeBrew)
```bash
brew update
brew install node
```
### Go 1.9 ( OSX )
```bash
brew update
brew install go
```
