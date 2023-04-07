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

## GraphScope 结果
| Dataset          | Algo         |           4 |           8 |         16 |        32 |        64 |       128 |
|:-----------------|:-------------|------------:|------------:|-----------:|----------:|----------:|----------:|
| datagen-9_0-fb   | SSSP         |   0.510691  |   0.48824   |   0.372447 |  0.297114 |  0.371892 |  0.46656  |
| datagen-9_0-fb   | WCC          |   0.615556  |   0.50544   |   0.443013 |  0.364699 |  0.406384 |  0.465751 |
| datagen-9_0-fb   | BFS          |   0.0859928 |   0.0849681 |   0.088553 |  0.112324 |  0.146063 |  0.184771 |
| datagen-9_0-fb   | PageRank     |   1.75913   |   1.17815   |   1.3446   |  2.30857  |  3.08905  |  6.45849  |
| datagen-9_0-fb   | PageRankPush |   9.88905   |   6.08231   |   3.5467   |  2.11667  |  1.6259   |  1.30261  |
| datagen-9_0-fb   | CDLP         |   8.76571   |   4.72595   |   2.65938  |  1.59541  |  1.35983  |  1.64206  |
| datagen-9_0-fb   | LCC          |  17.6273    |  13.7224    |  12.1082   | 10.2391   | 10.1883   | 10.4544   |
| datagen-9_1-fb   | SSSP         |   0.599374  |   0.506878  |   0.403174 |  0.330983 |  0.410524 |  0.494533 |
| datagen-9_1-fb   | WCC          |   0.689     |   0.594823  |   0.475955 |  0.356698 |  0.420222 |  0.423814 |
| datagen-9_1-fb   | BFS          |   0.145744  |   0.12199   |   0.106715 |  0.126387 |  0.165193 |  0.215232 |
| datagen-9_1-fb   | PageRank     |   2.16996   |   1.41804   |   1.4547   |  2.31453  |  2.86342  |  5.85172  |
| datagen-9_1-fb   | PageRankPush |  12.3126    |   7.38088   |   4.41713  |  2.59236  |  1.97211  |  1.56606  |
| datagen-9_1-fb   | CDLP         |  11.064     |   5.95194   |   3.28287  |  1.9392   |  1.5147   |  1.73371  |
| datagen-9_1-fb   | LCC          |   9.78403   |   5.44963   |   3.23397  |  2.10828  |  1.50603  |  1.29902  |
| datagen-9_2-zf   | SSSP         |   1.57493   |   0.997736  |   0.747836 |  0.571627 |  0.532632 |  0.58709  |
| datagen-9_2-zf   | WCC          |   1.56048   |   0.930606  |   0.669733 |  0.5131   |  0.493232 |  0.567052 |
| datagen-9_2-zf   | BFS          |   1.10283   |   0.679527  |   0.514977 |  0.40565  |  0.405189 |  0.494274 |
| datagen-9_2-zf   | PageRank     |   3.75888   |   1.89699   |   1.73858  |  2.46797  |  2.32266  |  6.53122  |
| datagen-9_2-zf   | PageRankPush |  11.9925    |   6.26418   |   3.54728  |  1.99692  |  1.31486  |  1.00145  |
| datagen-9_2-zf   | CDLP         |  17.7314    |   9.17845   |   4.97833  |  2.86923  |  1.94616  |  1.81895  |
| datagen-9_2-zf   | LCC          |  22.3425    |  16.6504    |  14.2579   | 11.993    | 11.7067   | 12.0219   |
| graph500-26      | WCC          |   1.1082    |   0.926019  |   1.00502  |  0.564612 |  0.609553 |  0.745868 |
| graph500-26      | BFS          |   0.237774  |   0.214197  |   0.195097 |  0.187831 |  0.209073 |  0.276362 |
| graph500-26      | PageRank     |   3.61796   |   2.28429   |   1.85178  |  2.34541  |  3.27753  |  8.62207  |
| graph500-26      | PageRankPush |  11.0111    |   7.28429   |   5.8238   |  2.94091  |  2.32276  |  1.9553   |
| graph500-26      | CDLP         |   8.63269   |   5.03195   |   3.24458  |  1.74793  |  1.27425  |  1.16841  |
| graph500-26      | LCC          | 237.056     | 109.003     |  60.8872   | 48.01     | 39.1552   | 37.6495   |
| com-friendster   | WCC          |   2.47038   |   1.8266    |   1.69116  |  1.70565  |  1.58129  |  1.15443  |
| com-friendster   | BFS          |   0.579584  |   0.516722  |   0.445386 |  0.392985 |  0.426046 |  0.514963 |
| com-friendster   | PageRank     |   9.39425   |   5.81878   |   3.9753   |  3.42918  |  3.98109  |  8.17949  |
| com-friendster   | PageRankPush |  21.4994    |  12.5509    |   8.77242  |  8.69801  |  6.89424  |  3.58938  |
| com-friendster   | CDLP         |  24.7726    |  13.6073    |   8.31172  |  5.86272  |  4.18771  |  2.86239  |
| com-friendster   | LCC          |  87.5087    |  63.8558    |  48.7848   | 40.4571   | 34.7831   | 33.2303   |
| datagen-sf10k-fb | SSSP         | nan         | nan         |   1.77466  |  1.19015  |  1.06746  |  1.07463  |
| datagen-sf10k-fb | WCC          | nan         | nan         |   2.41394  |  1.70142  |  1.34308  |  1.37707  |
| datagen-sf10k-fb | BFS          | nan         | nan         |   0.251214 |  0.275202 |  0.323299 |  0.343486 |
| datagen-sf10k-fb | PageRank     | nan         | nan         |   4.60833  |  3.93996  |  4.39752  |  7.86756  |
| datagen-sf10k-fb | PageRankPush | nan         | nan         |  23.0443   | 13.0355   |  7.90186  |  5.44362  |
| datagen-sf10k-fb | CDLP         | nan         | nan         |  19.8431   | 10.505    |  5.99665  |  3.87378  |
| datagen-sf10k-fb | LCC          | nan         | nan         |  59.1984   | 45.7294   | 38.1072   | 45.3516   |
| graph500-30      | WCC          | nan         | nan         | nan        |  8.17802  |  7.83467  |  9.54719  |
| graph500-30      | BFS          | nan         | nan         | nan        |  1.90809  |  1.4565   |  1.19011  |
| graph500-30      | PageRank     | nan         | nan         | nan        | 19.996    | 12.8333   | 11.8368   |
| graph500-30      | PageRankPush | nan         | nan         | nan        | 42.1587   | 34.3007   | 34.3193   |
| graph500-30      | CDLP         | nan         | nan         | nan        | 26.1064   | 17.5927   | 13.7508   |

## Gemini 结果
| Dataset        | Algo     | 4                   | 8                   | 16                 | 32                 | 64                 | 128                |
|:---------------|:---------|:--------------------|:--------------------|:-------------------|:-------------------|:-------------------|:-------------------|
| datagen-9_0-fb | sssp     | 0.8053728333333333  | 0.5226183333333333  | 0.8586124999999999 | 1.3831135          | 2.2333875          | 3.6935805          |
| datagen-9_0-fb | cc       | 1.0162006666666665  | 0.7787673333333333  | 0.8856101666666666 | 1.2793086666666666 | 2.0744425          | 2.327325166666667  |
| datagen-9_0-fb | bfs      | 0.892343            | 0.4924961666666667  | 0.8900586666666666 | 1.4927236666666666 | 2.4605573333333335 | 3.7531301666666668 |
| datagen-9_0-fb | pagerank | 1.5254363333333334  | 1.2740528333333334  | 1.4504188333333332 | 2.418158333333333  | 4.308637833333333  | 5.088514333333333  |
| datagen-9_1-fb | sssp     | 0.7715644999999999  | 0.5762113333333333  | 0.7751803333333335 | 1.3855373333333334 | 1.9158606666666669 | 2.3795261666666665 |
| datagen-9_1-fb | cc       | 1.1878525000000002  | 0.8474530000000001  | 1.0333035          | 1.3663976666666666 | 2.14714            | 2.4785238333333335 |
| datagen-9_1-fb | bfs      | 0.8412458333333332  | 0.5867428333333333  | 0.8946503333333332 | 1.5167826666666666 | 2.2800491666666667 | 3.7710531666666665 |
| datagen-9_1-fb | pagerank | 1.7379196666666665  | 1.3864443333333332  | 1.5510031666666668 | 2.39945            | 4.216423333333334  | 5.798560333333334  |
| datagen-9_2-zf | sssp     | 0.38717533333333337 | 0.19432183333333333 | 0.3032898333333333 | 0.5476476666666666 | 0.6548073333333333 | 0.8198435000000001 |
| datagen-9_2-zf | cc       | 7.581183666666667   | 3.7941349999999994  | 4.1425095          | 5.429256           | 8.006300999999999  | 12.2715015         |
| datagen-9_2-zf | bfs      | 0.3822085           | 0.21008133333333331 | 0.3038436666666667 | 0.5367196666666667 | 0.7934136666666666 | 0.9510366666666666 |
| datagen-9_2-zf | pagerank | 5.858408166666667   | 2.6943021666666667  | 2.1858745          | 2.453235333333333  | 3.7909755          | 6.549142499999999  |
| graph500-26    | sssp     | N/A                 | N/A                 | N/A                | N/A                | N/A                | N/A                |
| graph500-26    | cc       | 1.3944146666666668  | 1.0537293333333333  | 1.1626121666666667 | 1.473000833333333  | 2.2932566666666667 | 3.8094821666666667 |
| graph500-26    | bfs      | 0.8395              | 0.44974783333333335 | 0.7355406666666666 | 1.1384248333333333 | 1.5342565000000004 | 2.2264061666666666 |
| graph500-26    | pagerank | 3.4029061666666665  | 2.685998833333333   | 2.622143166666666  | 2.7635039999999997 | 4.374390333333333  | 7.9919425          |
| com-friendster | sssp     | N/A                 | N/A                 | N/A                | N/A                | N/A                | N/A                |
| com-friendster | cc       | 4.7264246666666665  | 3.3051865           | 3.5557415000000003 | 4.4265291666666675 | 5.772927           | 8.4606045          |
| com-friendster | bfs      | 2.3036214999999998  | 1.4610973333333332  | 2.1071563333333336 | 3.168636           | 4.7257115          | 7.2656643333333335 |
| com-friendster | pagerank | 6.2419641666666665  | 4.953440999999999   | 4.406334666666667  | 4.440775833333333  | 5.5925815000000005 | 8.633276666666667  |
