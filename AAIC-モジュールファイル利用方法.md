AAICでは開発環境/アプリケーション環境を[Environment Modules](http://modules.sourceforge.net/)で管理しています。moduleコマンドを使用することでアプリケーションの利用に必要な環境変数を統一的に設定することが可能です。

## 利用方法

### 利用可能なモジュールの一覧表示

利用可能なモジュール一覧は```avail```サブコマンドで表示できます。

```bash
$ module avail

-------------- /system/apps/modules/modulefiles/compilers --------------
gcc/4.8.5 gcc/5.5.0 pgi/16.10 pgi/17.1

-------------- /system/apps/modules/modulefiles/devtools ---------------
bazel/0.5.3          intel_mkl/2017.1.132 R/3.3.1

---------------- /system/apps/modules/modulefiles/gpgpu ----------------
cuda/10.0/10.0.130 cuda/9.2/9.2.88.1  cudnn/7.5/7.5.0
cuda/10.1/10.1.243 cudnn/5.1/5.1.10   cudnn/7.6/7.6.5
cuda/10.2/10.2.89  cudnn/5.1/5.1.5    gdrcopy/2.0
cuda/8.0/8.0.44    cudnn/6.0/6.0.21   nccl/1.3/1.3.4-1
cuda/8.0/8.0.61    cudnn/7.0/7.0.5    nccl/1.3/1.3.5-1
cuda/8.0/8.0.61.2  cudnn/7.1/7.1.3    nccl/2.1/2.1.15-1
cuda/9.0/9.0.176   cudnn/7.1/7.1.4    nccl/2.2/2.2.13-1
cuda/9.0/9.0.176.3 cudnn/7.2/7.2.1    nccl/2.3/2.3.5-2
cuda/9.0/9.0.176.4 cudnn/7.3/7.3.1    nccl/2.3/2.3.7-1
cuda/9.1/9.1.85.3  cudnn/7.4/7.4.1    nccl/2.4/2.4.2-1
cuda/9.2/9.2.148.1 cudnn/7.4/7.4.2    nccl/2.5/2.5.6-1

----------------- /system/apps/modules/modulefiles/mpi -----------------
mvapich/mvapich2/2.3        mvapich/mvapich2-gdr/2.3rc1
mvapich/mvapich2-gdr/2.3    openmpi/2.1.6
mvapich/mvapich2-gdr/2.3.1  openmpi/3.0.6
mvapich/mvapich2-gdr/2.3a   openmpi/3.1.6

-------------- /system/apps/modules/modulefiles/runtimes ---------------
singularity/2.6.1
```

### モジュールのロード

デフォルトではモジュールはロードされていません。```load```サブコマンドで明示的にモジュールをロードしてください。
以下はCUDA 10.2.89とOpenMPI 3.1.6をロードする例です。

```bash
$ module load cuda/10.2/10.2.89
$ module load openmpi/3.1.6
```

ロード済みのモジュールは```list```サブコマンドで表示できます。

```bash
$ module list
Currently Loaded Modulefiles:
  1) cuda/10.2/10.2.89   2) openmpi/3.1.6
````

### モジュールのアンロード

特定のロード済みモジュールをアンロードする場合は```unload```サブコマンドを使用してください。

```bash
$ module unload openmpi/3.1.6

$ module list
Currently Loaded Modulefiles:
  1) cuda/10.2/10.2.89
```

ロード済みモジュールを全てアンロードする場合は```purge```サブコマンドを使用してください。

```bash
$ module purge

$ module list
No Modulefiles Currently Loaded.
```

### モジュールの詳細表示

モジュールの詳細は```show```サブコマンドで表示できます。
```bash
$ module show cuda/10.2/10.2.89
-------------------------------------------------------------------
/system/apps/modules/modulefiles/gpgpu/cuda/10.2/10.2.89:

module-whatis    cuda 10.2.89
conflict         cuda
prepend-path     CUDA_HOME /system/apps/cuda/10.2.89
prepend-path     CUDA_PATH /system/apps/cuda/10.2.89
prepend-path     PATH /system/apps/cuda/10.2.89/bin
prepend-path     LD_LIBRARY_PATH /system/apps/cuda/10.2.89/lib64
prepend-path     CPATH /system/apps/cuda/10.2.89/include
prepend-path     LIBRARY_PATH /system/apps/cuda/10.2.89/lib64
prepend-path     MANPATH /system/apps/cuda/10.2.89/doc/man
-------------------------------------------------------------------

```

## MPIを使用する際の注意事項

バッチサービスにて、MPIを使用し複数ノードに渡ってプログラムを実行する場合、ロードしたモジュールはマスターノード以外では有効になりません。mpirunコマンドの -x オプションに環境変数```LD_LIBRARY_PATH```を指定し、他のノードのプロセスにも反映させてください。
```
例) mpirun -x PATH -x LD_LIBRARY_PATH ...
```

また、MPIとCUDAモジュールを組み合わせて利用する場合は、ジョブスクリプトの冒頭で```#PBS -v NQSII_CUDA_MODVER=```を設定してください。

```bash
#!/bin/sh
#PBS -T openmpi
#PBS -v NQSII_CUDA_MODVER=9.2/9.2.148.1

module load cuda/9.2/9.2.148.1
module load openmpi/2.1.6
```
