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

## 2. GPU環境の構築

### CUDA のインストール

```bash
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
    $ pyenv install 3.6.7
    $ pyenv virtualenv 3.6.7 cookbook
    $ cd </path/to/repository>
    $ pyenv local cookbook
    ``` 
    以下のコマンドで、 python が 3.6.7 となっていることを確認
    ```
    $ python --version
    Python 3.6.7
    ```
3. ライブラリのインストール
    ```
    $ pip install pip-tools
    $ pip-compile
    $ pip-sync
    ```
