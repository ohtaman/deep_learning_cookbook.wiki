# GCE上での環境構築手順

## 1. VM の作成
   - マシンタイプ
     - vCPU x 4
     - メモリ 15G
     - GPU Test P4 x 1
   - ネットワーク
     - Jupyterにアクセスできるよう適当なポートを開放
   - Ubuntu 16.04 LTS
   - ディスクサイズ 128G
   - swapon で 32G のスワップファイル

## 2. GPU環境の構築

### CUDA のインストール

```bash
$ sudo apt-key adv --fetch-keys http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/7fa2af80.pub
$ curl -O http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/cuda-repo-ubuntu1604_10.0.130-1_amd64.deb
$ sudo dpkg -i ./cuda-repo-ubuntu1604_10.0.130-1_amd64.deb 
$ sudo apt update
$ sudo apt install cuda-9.0
$ sudo reboot
```

再起動後 `nvidia-smi` コマンドで以下のような画面がでたら完了

```
$ nvidia-smi
Sat Dec 15 20:24:07 2018       
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 384.130                Driver Version: 384.130                   |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  Tesla P4            Off  | 00000000:00:04.0 Off |                    0 |
| N/A   38C    P8     6W /  75W |     81MiB /  7606MiB |      0%      Default |
+-------------------------------+----------------------+----------------------+
                                                                               
+-----------------------------------------------------------------------------+
| Processes:                                                       GPU Memory |
|  GPU       PID   Type   Process name                             Usage      |
|=============================================================================|
|    0      1776      G   /usr/lib/xorg/Xorg                            81MiB |
+-----------------------------------------------------------------------------+
```

### cuDNNのインストール

1. [https://developer.nvidia.com/rdp/cudnn-download](https://developer.nvidia.com/rdp/cudnn-download) でアカウント作成(Joinをクリック) & ログイン後、 `Download cuDNN v7.x.x (MM D,YYYY), for CUDA 9.0` を選択し、以下の2ファイルをダウンロード
   - cuDNN Runtime Library for Ubuntu16.04 (Deb)
   - cuDNN Developer Library for Ubuntu16.04 (Deb)
   ※ バイナリで配布されている TensorFlow (r1.12.0) は CUDA 9.0 用になっているので、 8.x、9.1、9.2、10.0 などでは動かない点に中い
2. `gcloud`コマンドをつかってvm上にアップロード
    ```bash
    local_pc$ gcloud compute scp --zone <Zone名> </path/to/libcudnn7-dev_7.4.1.5-1+cuda9.0_amd64.deb> <ユーザー名>@<VM名>:
    local_pc$ gcloud compute scp --zone <Zone名> </path/to/libcudnn7_7.4.1.5-1+cuda9.0_amd64.deb> <ユーザー名>@<VM名>:
    ```
3. インストール
    ```
    $ sudo dpkg -i libcudnn7*
    ```

## 3. Python環境の構築

1. pyenv + pyenv-virtualenv の設定 (optional)
    ```
    $ sudo apt install zlib1g-dev libbz2-dev libreadline6-dev libsqlite3-dev libssl-dev
    $ git clone git://github.com/yyuu/pyenv.git ~/.pyenv
    $ git clone https://github.com/yyuu/pyenv-virtualenv.git ~/.pyenv/plugins/pyenv-virtualenv
    $ git clone https://github.com/yyuu/pyenv-pip-rehash.git ~/.pyenv/plugins/pyenv-pip-rehash
    ```
    `~/.profile` に以下の内容を追加
    ```
    export PYENV_ROOT=$HOME/.pyenv
    export PATH=$PYENV_ROOT/bin:$PATH
    if command -v pyenv 1>/dev/null 2>&1; then
      eval "$(pyenv init -)"
      eval "$(pyenv virtualenv-init -)"
    fi
    ```
    ./profile を読み込み直して、pyenvが起動できればOK
    ```
    $ source ~/.profile
    $ pyenv --version
    pyenv 1.2.8-5-gec9fb54
    ```
## 4. プロジェクトの設定
1. リポジトリのclone
    ```
    $ git clone <path/to/repository: https://github.com/ohtaman/deep_learning_cookbook.git>
    ```
2. pyenvの設定
    ```
    $ CONFIGURE_OPTS="--enable-shared" pyenv install 3.6.7  # CONFIGURE_OPTSはOpenCVのインストールに必要
    $ pyenv virtualenv 3.6.7 cookbook
    $ cd </path/to/repository>
    $ pyenv local cookbook
    ``` 
    以下のコマンドで、 python が 3.6.7 となっていることを確認
    ```
    $ python --version
    Python 3.6.7
    ```
3. Pythonライブラリのインストール
    ```
    $ pip install pip-tools
    $ pip-compile
    $ pip-sync
    ```
requirements.txt はこのページ最下部の以下のとおり

4. Python以外のライブラリインストール
    8章で Berkeley DB を使っている
        ```
        $ sudo apt install libdb-dev
        ```
    6章で 7z を解凍している
        ```
        $ sudo apt install p7zip-full
        ```
    15章でlibrosaを利用している
        ```
        $ sudo apt install ffmpeg
        ```


## 5. 確認
pythonでtensorflowを呼び出して、きちんと動作することを確認(最後に `3` と表示されることを確認)
```python
>>> import tensorflow as tf
>>> v = tf.Variable(3)
>>> with tf.Session() as sess:
...     sess.run(tf.global_variables_initializer())
...     print(sess.run(v))
... 
2018-12-15 21:38:14.524388: I tensorflow/core/platform/cpu_feature_guard.cc:141] Your CPU supports instructions that this TensorFlow binary was not compiled to use: AVX2 FMA
2018-12-15 21:38:15.414520: I tensorflow/stream_executor/cuda/cuda_gpu_executor.cc:964] successful NUMA node read from SysFS had negative value (-1), but there must be at least one NUMA node, so returning NUMA node zero
2018-12-15 21:38:15.414818: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1432] Found device 0 with properties: 
name: Tesla P4 major: 6 minor: 1 memoryClockRate(GHz): 1.1135
pciBusID: 0000:00:04.0
totalMemory: 7.43GiB freeMemory: 7.22GiB
2018-12-15 21:38:15.414860: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1511] Adding visible gpu devices: 0
2018-12-15 21:38:30.517278: I tensorflow/core/common_runtime/gpu/gpu_device.cc:982] Device interconnect StreamExecutor with strength 1 edge matrix:
2018-12-15 21:38:30.517334: I tensorflow/core/common_runtime/gpu/gpu_device.cc:988]      0 
2018-12-15 21:38:30.517343: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1001] 0:   N 
2018-12-15 21:38:30.517589: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1115] Created TensorFlow device (/job:localhost/replica:0/task:0/device:GPU:0 with 6961 MB memory) -> physical GPU (device: 0, name: Tesla P4, pci bus id: 0000:00:04.0, compute capability: 6.1)
3
```

## 5. その他の設定

1. jupyter notebook のパスワード設定
   tokenでのアクセスは面倒なので、[このQiitaの記事](https://qiita.com/SaitoTsutomu/items/aee41edf1a990cad5be6)を参考にパスワードを設定しておく
2. runipy のインストール
   notebook を立ち上げておくのは面倒なので、`runipy`を入れておいて、notebookをコマンドで実行できるようにしておく
   ```
   $ pip install runipy
   ```

## opencv のインストール

- https://www.pyimagesearch.com/2018/05/28/ubuntu-18-04-how-to-install-opencv/

```
$ cmake -D CMAKE_BUILD_TYPE=RELEASE \
	-D CMAKE_INSTALL_PREFIX=~/.pyenv/versions/cookbook \
	-D OPENCV_ENABLE_NONFREE=ON \
	-D PYTHON_EXECUTABLE=~/.pyenv/versions/cookbook/bin/python \
        -D BUILD_opencv_python3=ON \
        -D WITH_CUDA=ON \
	-D BUILD_EXAMPLES=ON ..
$ make -j4
$ make install
```

**pip-compileで生成されたrequirements.txt (後日修正あり)**
```
#
# This file is autogenerated by pip-compile
# To update, run:
#
#    pip-compile --output-file requirements.txt requirements.in
#
absl-py==0.6.1            # via tensorflow-gpu
args==0.1.0               # via clint
astor==0.7.1              # via tensorflow-gpu
audioread==2.1.5          # via librosa
backports.csv==1.0.5      # via internetarchive
beautifulsoup4==4.6.0     # via bs4
bleach==1.5.0             # via nbconvert
boto3==1.5.9              # via smart-open
boto==2.48.0              # via smart-open
botocore==1.8.23          # via boto3, s3transfer
bs4==0.0.1
bz2file==0.98             # via smart-open
certifi==2017.11.5        # via requests
chardet==3.0.4            # via requests
click-plugins==1.0.3      # via fiona
click==6.7                # via click-plugins, cligj
cligj==0.4.0              # via fiona
clint==0.5.1              # via internetarchive
cycler==0.10.0            # via matplotlib
decorator==4.1.2          # via ipython, librosa, traitlets
descartes==1.1.0          # via geopandas
docopt==0.6.2             # via internetarchive
docutils==0.14            # via botocore
entrypoints==0.2.3        # via nbconvert
fiona==1.7.11.post1       # via geopandas
flickrapi==2.4.0
gast==0.2.0               # via tensorflow-gpu
gensim==3.2.0
geopandas==0.3.0
grpcio==1.17.1            # via tensorboard, tensorflow-gpu
h5py==2.8.0
html5lib==0.9999999       # via bleach
idna==2.6                 # via requests
imageio==2.4.1
internetarchive==1.7.6
ipykernel==4.7.0          # via ipywidgets, jupyter, jupyter-console, notebook, qtconsole
ipython-genutils==0.2.0   # via nbformat, notebook, qtconsole, traitlets
ipython==6.2.1
ipywidgets==7.1.0         # via jupyter
jedi==0.11.1              # via ipython
jinja2==2.10              # via nbconvert, notebook
jmespath==0.9.3           # via boto3, botocore
joblib==0.11              # via librosa
jsonpatch==1.21           # via internetarchive
jsonpointer==2.0          # via jsonpatch
jsonschema==2.6.0         # via nbformat
jupyter-client==5.2.1     # via ipykernel, jupyter-console, notebook, qtconsole
jupyter-console==5.2.0    # via jupyter
jupyter-core==4.4.0       # via jupyter-client, nbconvert, nbformat, notebook, qtconsole
jupyter==1.0.0
keras-applications==1.0.6  # via tensorflow-gpu
keras-preprocessing==1.0.5  # via tensorflow-gpu
keras==2.1.2
librosa==0.6.0
llvmlite==0.22.0          # via numba
markdown==2.6.11          # via tensorboard
markupsafe==1.0           # via jinja2
matplotlib==2.1.1
mistune==0.8.3            # via nbconvert
munch==2.2.0              # via fiona
mwparserfromhell==0.5
nbconvert==5.3.1          # via jupyter, notebook
nbformat==4.4.0           # via ipywidgets, nbconvert, notebook
notebook==5.6.0
numba==0.37.0             # via resampy
numpy==1.14.0             # via gensim, h5py, imageio, keras, keras-applications, keras-preprocessing, librosa, matplotlib, numba, pandas, resampy, scipy, tensorboard, tensorflow-gpu
oauthlib==2.1.0           # via requests-oauthlib
pandas==0.22.0            # via geopandas
pandocfilters==1.4.2      # via nbconvert
parso==0.1.1              # via jedi
pexpect==4.3.1            # via ipython
pickleshare==0.7.4        # via ipython
pillow==5.2.0
plyvel==1.0.4
prometheus-client==0.3.1  # via notebook
prompt-toolkit==1.0.15    # via ipython, jupyter-console
protobuf==3.6.1           # via tensorboard, tensorflow-gpu
ptyprocess==0.5.2         # via pexpect, terminado
pygments==2.2.0           # via ipython, jupyter-console, nbconvert, qtconsole
pyparsing==2.2.0          # via matplotlib
pyproj==1.9.5.1           # via geopandas
python-dateutil==2.6.1    # via botocore, jupyter-client, matplotlib, pandas
pytz==2017.3              # via matplotlib, pandas
pyyaml==3.12              # via keras
pyzmq==17.1.2             # via jupyter-client, notebook
qtconsole==4.3.1          # via jupyter
requests-oauthlib==1.0.0  # via flickrapi
requests-toolbelt==0.8.0  # via flickrapi
requests==2.18.4          # via flickrapi, internetarchive, requests-oauthlib, requests-toolbelt, smart-open, spotipy
resampy==0.2.0            # via librosa
s3transfer==0.1.12        # via boto3
schema==0.6.7             # via internetarchive
scikit-learn==0.19.1      # via librosa, sklearn
scipy==1.0.0              # via gensim, keras, librosa, resampy
send2trash==1.5.0         # via notebook
shapely==1.6.4.post1      # via geopandas
simplegeneric==0.8.1      # via ipython
six==1.11.0               # via absl-py, bleach, cycler, fiona, flickrapi, gensim, grpcio, h5py, html5lib, internetarchive, keras, keras-preprocessing, librosa, matplotlib, munch, prompt-toolkit, protobuf, python-dateutil, resampy, tensorboard, tensorflow-gpu, traitlets
sklearn==0.0
smart-open==1.5.6         # via gensim
spotipy==2.4.4
tensorboard==1.12.1       # via tensorflow-gpu
tensorflow-gpu==1.12.0
termcolor==1.1.0          # via tensorflow-gpu
terminado==0.8.1          # via notebook
testpath==0.3.1           # via nbconvert
tornado==4.5.3            # via ipykernel, notebook, terminado
tqdm==4.19.5
traitlets==4.3.2          # via ipykernel, ipython, ipywidgets, jupyter-client, jupyter-core, nbconvert, nbformat, notebook, qtconsole
urllib3==1.22             # via requests
wcwidth==0.1.7            # via prompt-toolkit
werkzeug==0.14.1          # via tensorboard
wheel==0.30.0             # via tensorboard, tensorflow-gpu
widgetsnbextension==3.1.0  # via ipywidgets
```