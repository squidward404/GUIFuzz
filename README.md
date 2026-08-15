## Download Dependencies
```bash
sudo apt-get update
sudo apt-get install -y \
    build-essential \
    pkg-config \
    libgtk-3-dev \
    libpsl-dev \
    libzstd-dev \
    libnghttp2-dev \
    libidn2-dev \
    librtmp-dev \
    libssh2-1-dev \
    libldap2-dev \
    libbrotli-dev
```
## Build and Run
```bash
mkdir -p build
cd build
cmake ..
cmake --build . -- -j$(nproc)

# Run the built executable
./GUIfuzz
```