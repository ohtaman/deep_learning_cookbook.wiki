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

1. [https://developer.nvidia.com/rdp/cudnn-download](https://developer.nvidia.com/rdp/cudnn-download) でアカウント作成 & ログイン後、 `Download cuDNN v7.x.x (MM D,YYYY), for CUDA 9.0` を選択
2. 

## 3. Python環境の構築

3. pyenv + pyenv-virtualenv の設定 (optional)
