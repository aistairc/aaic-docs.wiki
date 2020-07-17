ここではMinicondaを使用し、下記の機械学習フレームワークをインストールする手順を説明します。

* PyTorch
* TensorFlow 2
* TensorFlow 1

詳細なインストール手順については、各フレームワークのドキュメントを参照してください。


## 環境

ここでは下記の組み合わせで作成した物理GPU付き仮想マシンインスタンスに機械学習フレームワークをインストールします。

| タイプ | 説明 |
| --- | --- |
| イメージ | ```GPU.Ubuntu-18.04.4-LTS``` |
| フレーバー| ```GPU.micro``` ```GPU.small``` ```GPU.normal``` ```GPU.large```のいずれか |

次のソフトウェアがインストール済みとします。```GPU.Ubuntu-18.04.4-LTS```から起動した仮想マシンインスタンスはインストール済みです。

| ソフトウェア | バージョン | インストール先         |
| ---          | ---        | ---                    |
| CUDA         | 10.1       | /usr/local/cuda-10.1 <br> /usr/local/cuda リンクが設定済み  |
| Miniconda3   | 4.8.2      | /home/ubuntu/miniconda3 |

----

## PyTorch

### PyTorch インストール手順

Minicondaを使用してPyTorchをインストールします。
基本的にはPyTorch用のConda環境を作成し、conda installするだけです。

```
$ conda create -n pytorch_p37 python=3.7
$ conda activate pytorch_p37
(pytorch_p37) $ conda install pytorch torchvision cudatoolkit=10.1 -c pytorch
```

----

## TensorFlow 2

ここではTensorFlow 2のインストール手順について説明します。

### cuDNN インストール手順

GPU対応のTensorFlowをインストールするにはcuDNNのインストールが必要です。
次の手順に従ってcuDNNをインストールしてください。

1. [NVIDIA Developer Program](https://developer.nvidia.com/accelerated-computing-developer) に登録します。
2. [cuDNN](https://developer.nvidia.com/cudnn) のページを開きます。
3. "Download cuDNN" を選択します。
4. 利用規約に同意し、ダウンロード可能なcuDNN一覧から`cuDNN v7.6.5, for CUDA 10.1` を選び、x86_64 アーキテクチャ向けの `cuDNN Library for Linux` をダウンロードします。
5. cuDNN tarファイルをダウンロードした後、ファイルを展開し内容物を /usr/local/cuda-10.1/ 以下にインストールします。

```
$ tar -xzvf cudnn-10.1-linux-x64-v7.6.5.32.tgz
$ sudo cp -i cuda/include/cudnn.h /usr/local/cuda/include
$ sudo cp -i cuda/lib64/libcudnn* /usr/local/cuda/lib64
$ sudo chmod a+r /usr/local/cuda/include/cudnn.h /usr/local/cuda/lib64/libcudnn*
```

### TensorFlow インストール手順

TensorFlow 2をインストールする手順は以下の通りです。

```
$ conda create -n tensorflow2_p37 python=3.7 pip
$ conda activate tensorflow2_p37
(tensorflow2_p37) $ pip install tensorflow
```

----

## TensorFlow 1

ここではTensorFlow 1のインストール手順について説明します。

### cuDNN インストール手順

GPU対応のTensorFlowをインストールするにはcuDNNのインストールが必要です。
また、TensorFlow 1はCUDA 10.0での動作をサポートしています。Tensorflow 1を利用する際は次のようにCUDA環境を10.0に切り替えてからご利用ください。

```
$ sudo rm /usr/local/cuda
$ sudo ln -s /usr/local/cuda-10.0 /usr/local/cuda
```

次の手順に従ってcuDNNをインストールしてください。

1. [NVIDIA Developer Program](https://developer.nvidia.com/accelerated-computing-developer) に登録します。
2. [cuDNN](https://developer.nvidia.com/cudnn) のページを開きます。
3. "Download cuDNN" を選択します。
4. 利用規約に同意し、`Archived cuDNN Releases` を選択します。
5. ダウンロード可能なcuDNN一覧から `Download cuDNN v7.4.2 (Dec 14, 2018), for CUDA 10.0` を選び、x86_64 アーキテクチャ向けの `cuDNN Library for Linux` をダウンロードします。
6. cuDNN tarファイルをダウンロードした後、ファイルを展開し内容物を /usr/local/cuda-10.0/ 以下にインストールします。

```
$ tar -xzvf cudnn-10.0-linux-x64-v7.4.2.24.tar.gz
$ sudo cp -i cuda/include/cudnn.h /usr/local/cuda/include
$ sudo cp -i cuda/lib64/libcudnn* /usr/local/cuda/lib64
$ sudo chmod a+r /usr/local/cuda/include/cudnn.h /usr/local/cuda/lib64/libcudnn*
```

### TensorFlow インストール手順

TensorFlow 1をインストールする手順は以下の通りです。

```
$ conda create -n tensorflow1_p37 python=3.7 pip
$ conda activate tensorflow1_p37
(tensorflow1_p37) $ pip install tensorflow-gpu==1.15
```

----

## 参考

* [cuDNN Installation Guide](https://docs.nvidia.com/deeplearning/sdk/cudnn-install/index.html)
* [PyTorch](https://pytorch.org/get-started/locally/)
* [TensorFlow](https://www.tensorflow.org/?hl=ja)
