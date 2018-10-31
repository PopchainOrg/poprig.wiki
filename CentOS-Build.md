## CentOS 7
**dependencies**
```
sudo yum update
sudo yum install git gcc gcc-c++ make cmake libmicrohttpd-devel autoconf automake libtool libstdc++-static openssl-devel libcurl
```
**install [libuv](https://github.com/libuv/libuv)**
```
git clone https://github.com/libuv/libuv.git 
cd libuv
./autogen.sh    
./configure    
make     
sudo make install 
```
**install poprig**
```
git clone https://github.com/PopchainOrg/poprig.git
cd poprig
mkdir build && cd build
cmake .. 
make
```
**[usage](https://github.com/PopchainOrg/poprig#usage)**

**Additional CMake options**
* -DWITH_LIBCPUID=OFF Disable libcpuid. Auto configuration of CPU after this will be very limited.
* -DWITH_HTTPD=ON Build with built in http server and API.