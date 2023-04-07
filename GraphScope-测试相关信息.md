Base OS: centos 7<br />依赖

- GCC 8.3.1
- make 3.82
- which  # boost dependency
- perl  # boost dependency
- Python 3.8  # vineyard dependency
- cmake v3.24.3
- openmpi 4.0.5
- gflags 2.2.2
- glog 0.6.0
- apache-arrow 10.0.1
- boost 1.74.0
- openssl 1.1.1
- zlib 1.2.11
- protobuf 21.9
- grpc 1.49.1
- libgrape-lite master
- vineyard 0.13.5
- libclang (python package)

依赖位置 [https://graphscope.oss-accelerate.aliyuncs.com/dependencies/dependencies.tar.gz](https://graphscope.oss-accelerate.aliyuncs.com/dependencies/dependencies.tar.gz)<br />libgrape-lite 位置： [https://graphscope.oss-accelerate.aliyuncs.com/dependencies/libgrape-lite.tar.gz](https://graphscope.oss-accelerate.aliyuncs.com/dependencies/libgrape-lite.tar.gz)<br />graphscope 位置：[https://graphscope.oss-accelerate.aliyuncs.com/dependencies/graphscope.tar.gz](https://graphscope.oss-accelerate.aliyuncs.com/dependencies/graphscope.tar.gz)<br />TODO(lxj): upload libgrape-lite to this location

<a name="V9rCV"></a>
## 数据文件
```bash
oss://graphscope/datasets/com-friendster.tar.zst
oss://graphscope/datasets/datagen-9_0-fb.tar.zst
oss://graphscope/datasets/datagen-9_1-fb.tar.zst
oss://graphscope/datasets/datagen-9_2-zf.tar.zst
oss://graphscope/datasets/graph500-26.tar.zst
```
<a name="JUef8"></a>
## 下载依赖文件和 GraphScope
```bash
curl -LO https://graphscope.oss-accelerate.aliyuncs.com/dependencies/dependencies.tar.gz
curl -LO https://graphscope.oss-accelerate.aliyuncs.com/dependencies/libgrape-lite.tar.gz
curl -LO https://graphscope.oss-accelerate.aliyuncs.com/dependencies/graphscope.tar.gz

# 解压所有文件，并将他们都放到 dependencies 目录下，目的是与下面的安装脚本假定目录的结构一致
mkdir -p workdir
tar xzf dependencies.tar.gz -C workdir/
tar xzf libgrape-lite.tar.gz -C workdir/dependencies/
tar xzf graphscope.tar.gz -C workdir/dependencies/
```
<a name="fdRbj"></a>
## 安装基础package 和 gcc-g++  python
```bash
yum install centos-release-scl-rh -y
yum install which perl make devtoolset-8-gcc-c++ rh-python38-python-pip -y
source /opt/rh/devtoolset-8/enable
source /opt/rh/rh-python38/enable
```
<a name="hoD4L"></a>
## 安装 GraphScope 依赖及 GraphScope
```bash
#!/bin/bash
set -euxo pipefail
# 先解压依赖到某个文件夹
# tar xzf dependencies.tar.gz
export DIR=/data/dependencies
# 这个是所有依赖和 GraphScope 的安装目录
export PREFIX=/data/install

mkdir -p ${PREFIX}
export PATH=${PREFIX}/bin/:${PATH}/
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH:-""}:${PREFIX}/lib:${PREFIX}/lib64

# 安装所有依赖。如果系统内已经存在某个依赖可以跳过，如果出现编译错误可能是因为版本问题，那么还是推荐安装这个特定版本的
# 安装 libclang
python3 -m pip install ${DIR}/libclang-16.0.0-py2.py3-none-manylinux2010_x86_64.whl

# 安装 cmake
bash ${DIR}/cmake-3.24.3-linux-x86_64.sh --skip-license --prefix=${PREFIX}

# 安装 gflags
cd ${DIR}/gflags-2.2.2
cmake . -DBUILD_SHARED_LIBS=ON \
    -DCMAKE_PREFIX_PATH="${PREFIX}" \
    -DCMAKE_INSTALL_PREFIX="${PREFIX}"
make -j && make install

# 安装 glog
cd ${DIR}/glog-0.6.0
cmake . -DBUILD_SHARED_LIBS=ON \
    -DCMAKE_PREFIX_PATH=${PREFIX} \
    -DCMAKE_INSTALL_PREFIX=${PREFIX}
make -j && make install

# 安装 boost
cd ${DIR}/boost_1_74_0
./bootstrap.sh --prefix=${PREFIX} --with-libraries=system,filesystem,context,program_options,regex,thread,random,chrono,atomic,date_time
./b2 install link=shared runtime-link=shared variant=release threading=multi

# 安装 openssl
cd ${DIR}/openssl-OpenSSL_1_1_1h
./config --prefix="${PREFIX}" -fPIC -shared
make -j
make install

# 安装 apache-arrow
cd ${DIR}/arrow-apache-arrow-10.0.1
mkdir -p build && cd build
cmake ../cpp \
    -DCMAKE_PREFIX_PATH=${PREFIX} \
    -DCMAKE_INSTALL_PREFIX=${PREFIX} \
    -DARROW_COMPUTE=ON \
    -DARROW_WITH_UTF8PROC=OFF \
    -DARROW_CSV=ON \
    -DARROW_FILESYSTEM=ON \
    -DARROW_IPC=ON \
    -DARROW_BUILD_BENCHMARKS=OFF \
    -DARROW_BUILD_EXAMPLES=OFF \
    -DARROW_BUILD_INTEGRATION=OFF \
    -DARROW_BUILD_UTILITIES=OFF \
    -DARROW_BUILD_TESTS=OFF \
    -DARROW_ENABLE_TIMING_TESTS=OFF \
    -DARROW_FUZZING=OFF \
    -DARROW_JEMALLOC=OFF \
    -DARROW_BUILD_SHARED=ON \
    -DARROW_BUILD_STATIC=OFF
make -j && make install

# 安装 openmpi，如果系统已经安装可以跳过
cd ${DIR}/openmpi-4.0.5
./configure --enable-mpi-cxx --disable-dlopen --prefix=${PREFIX}
make -j$(nproc)
make install

# 安装 protobuf
cd ${DIR}/protobuf-21.9
./configure --prefix="${PREFIX}" --enable-shared --disable-static
make -j$(nproc)
make install

# 安装 zlib
cd ${DIR}/zlib-1.2.11
cmake . -DCMAKE_INSTALL_PREFIX="${PREFIX}" \
    -DCMAKE_PREFIX_PATH="${PREFIX}" \
    -DBUILD_SHARED_LIBS=ON
make -j$(nproc)
make install

# 安装 grpc
cd ${DIR}/grpc
cmake . -DCMAKE_INSTALL_PREFIX="${PREFIX}" \
    -DCMAKE_PREFIX_PATH="${PREFIX}" \
    -DBUILD_SHARED_LIBS=ON \
    -DgRPC_INSTALL=ON \
    -DgRPC_BUILD_TESTS=OFF \
    -DgRPC_BUILD_CSHARP_EXT=OFF \
    -DgRPC_BUILD_GRPC_CSHARP_PLUGIN=OFF \
    -DgRPC_BUILD_GRPC_NODE_PLUGIN=OFF \
    -DgRPC_BUILD_GRPC_OBJECTIVE_C_PLUGIN=OFF \
    -DgRPC_BUILD_GRPC_PHP_PLUGIN=OFF \
    -DgRPC_BUILD_GRPC_PYTHON_PLUGIN=OFF \
    -DgRPC_BUILD_GRPC_RUBY_PLUGIN=OFF \
    -DgRPC_BACKWARDS_COMPATIBILITY_MODE=ON \
    -DgRPC_PROTOBUF_PROVIDER=package \
    -DgRPC_ZLIB_PROVIDER=package \
    -DgRPC_SSL_PROVIDER=package \
    -DOPENSSL_ROOT_DIR="${PREFIX}" \
    -DCMAKE_CXX_FLAGS="-fpermissive"
make -j
make install

# 安装 libgrape-lite
cd ${DIR}/v6d-0.13.4/modules/graph/thirdparty/libgrape-lite
cmake . -DCMAKE_PREFIX_PATH="${PREFIX}" \
    -DCMAKE_INSTALL_PREFIX="${PREFIX}"
make -j
make install

# 安装 vineyard
cd ${DIR}/v6d-0.13.4
cmake . -DCMAKE_PREFIX_PATH="${PREFIX}" \
    -DCMAKE_INSTALL_PREFIX="${PREFIX}" \
    -DBUILD_VINEYARD_TESTS=OFF \
    -DBUILD_SHARED_LIBS=ON \
    -DBUILD_VINEYARD_PYTHON_BINDINGS=OFF
make -j4
make install

# 安装 graphscope
cd ${DIR}/graphscope/analytical_engine
mkdir -p build && cd build
cmake ..  -DCMAKE_PREFIX_PATH=${PREFIX} \
    -DCMAKE_INSTALL_PREFIX=${PREFIX} \
    -DNETWORKX=OFF \
    -DENABLE_JAVA_SDK=OFF \
    -DBUILD_TESTS=ON
make -j
make install

echo "Install complete, you could find the binary file in the ${PREFIX}/bin"
# 所有依赖及 graphscope 安装完毕，可执行文件位于 ${PREFIX}/bin/ 
```
<a name="GALKS"></a>
## GraphScope执行
考虑到载图时间较长，GraphScope支持对图作序列化，在将原始图文件（边文件.e 和点文件 .v）载入内存后，可以生成序列化文件。从序列化文件载图的速度远快于从原始文件中载图。

