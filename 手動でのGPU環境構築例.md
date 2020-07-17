AAIC OpenStack環境にて、GPU割り当てフレーバーと、通常の起動元イメージの組み合わせで作成した仮想マシンインスタンスに、GPUドライバー及びCUDAをインストールする手順の例です。

大まかな手順:

1. インスタンスの作成
2. 開発者ツールをインストール
3. NVIDIA GPUドライバー、CUDAのインストール
4. 再起動
5. Minicondaのインストール

----

## 詳細

### インスタンスの作成

この例では、下記の組み合わせで作成した仮想マシンインスタンスにGPU環境を構築します。

| リソース種別 | 説明 |
| --- | --- |
| イメージ | ```Ubuntu-18.04.4-LTS``` |
| フレーバー| ```GPU.micro``` ```GPU.small``` ```GPU.normal``` ```GPU.large```のいずれか |

[[仮想マシンインスタンスの作成|仮想マシンインスタンスの操作#仮想マシンインスタンスの作成]]に沿って仮想マシンインスタンスを作成してください。

### 開発者ツールをインストール

インスタンスを作成後、NVIDIA GPUドライバーのインストール及び、フレームワークのサンプルプログラムを実行するのに必要なパッケージ
をインストールします。

```
$ sudo apt update
$ sudo apt upgrade
$ sudo apt install build-essential unzip
```

###  NVIDIA GPUドライバー、CUDAのインストール

NVIDIA GPUドライバー及びCUDAをネットワーク経由でインストールします。

CUDAのリポジトリを設定し、キャッシュを更新します。

```
$ wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/cuda-ubuntu1804.pin
$ sudo mv -i cuda-ubuntu1804.pin /etc/apt/preferences.d/cuda-repository-pin-600
$ sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/7fa2af80.pub
$ sudo add-apt-repository "deb http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/ /"
$ sudo apt update
```

```apt update```コマンドでキャッシュを更新した後、CUDAをインストールします。
NVIDIA GPUドライバーはCUDAの依存パッケージとして一緒にインストールされます。

```
$ sudo apt install --no-install-recommends cuda-10-2 cuda-10-1 cuda-10-0
```

インストール後、PATH、LD_LIBRARY_PATH環境変数を設定するためのファイルを用意します。

```
$ sudo vi /etc/profile.d/cuda.sh
$ cat /etc/profile.d/cuda.sh
export PATH=/usr/local/cuda/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/cuda/lib64:/usr/local/cuda/extras/CUPTI/lib64:$LD_LIBRARY_PATH
```

#### CUDAシンボリックリンク変更（任意）

デフォルトでは```/usr/local/cuda```のシンボリックリンクがCUDA 10.2を指しています。

2020年5月現在では、Minicondaからインストールする機械学習フレームワークのバイナリの多くはCUDA 10.1までしか対応していません。
機械学習フレームワークの開発実行環境としてMinicondaを利用する場合は、シンボリックリンク先をCUDA 10.1に変更します。

```
$ sudo rm -i /usr/local/cuda
$ sudo ln -s /usr/local/cuda-10.1 /usr/local/cuda
```

NVIDIA GPUドライバー、CUDAをインストール後、仮想マシンを再起動します。


### Minicondaのインストール

機械学習フレームワークの開発実行環境としてMinicondaをインストールする場合の手順です。

```
$ wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
$ bash Miniconda3-latest-Linux-x86_64.sh -b
$ eval "$(/home/ubuntu/miniconda3/bin/conda shell.bash hook)"
$ conda init
$ conda config --set auto_activate_base false
```

