AAIC OpenStackで提供している[[GPU環境設定済みイメージ|AAIC OpenStackリソース情報#GPU環境設定済みイメージ]]は、```/usr/local/```以下に複数バージョンのCUDAをインストールしています。

```
$ ls -ld /usr/local/cuda*
lrwxrwxrwx  1 root root   20 May 12 02:45 /usr/local/cuda -> /usr/local/cuda-10.1
drwxr-xr-x 16 root root 4096 Apr 27 07:43 /usr/local/cuda-10.0
drwxr-xr-x 15 root root 4096 May 12 02:40 /usr/local/cuda-10.1
drwxr-xr-x 16 root root 4096 Apr 27 07:47 /usr/local/cuda-10.2
```

環境変数```PATH```および```LD_LIBRARY_PATH```はシンボリックリンク```/usr/local/cuda/```以下を指します。

```
$ cat /etc/profile.d/cuda.sh
export PATH=/usr/local/cuda/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/cuda/lib64:/usr/local/cuda/extras/CUPTI/lib64:$LD_LIBRARY_PATH
```

CUDAのバージョンを切り替える際は、シンボリックリンク```/usr/local/cuda/```を使用するCUDAのディレクトリに張り直してくだい。

```
$ sudo rm -i /usr/local/cuda
$ sudo ln -s /usr/local/cuda-10.2 /usr/local/cuda
```

