NQSIIバッチサービスの利用方法、およびMPIジョブの投入方法の詳細については、産総研イントラSharePointのAAICポータルサイト`AAIC利用の手引き`および`NQSII利用の手引き`をご参照ください。

---

# NQSII Tips

## MPI実行時の環境変数について

ジョブスクリプト内で`exoprt`文や`module load`で設定した環境変数は、マスターノードにしか反映されません。

`mpirun`コマンドの`-x`オプションで、MPIプロセスに渡す環境変数を指定できます。下記は環境変数`PATH`、`LD_LIBRARY_PATH`をMPIプロセスに渡す例です。


```
$ mpirun -x PATH -x LD_LIBRARY_PATH ./jobscript.sh
```

ジョブスクリプト内で`module load`した場合は、`-x LD_LIBRARY_PATH`の指定が必須となります。

---


## ジョブの実行順序指定について

特定のジョブの終了を待って後続のジョブを実行する等、ジョブの実行順序を指定することが可能です。

### 1. qsubコマンドの実行順制御オプション

qsubコマンドの`--after`オプションでジョブの実行順を指定できます。`--after`オプションには先行するジョブのRequestIDを指定します。
以下はRequestID: 627270.bsv001の終了を待って後続のジョブを実行する例です。

```
$ qsub ./job.sh
Request 627270.bsv001 submitted to queue: cq.

$ qsub --after 627270.bsv001 ./job.sh
Request 627284.bsv001 submitted to queue: cq.

$ qstat
RequestID       ReqName  UserName Queue     Pri STT S   Memory      CPU   Elapse R H M Jobs
--------------- -------- -------- -------- ---- --- - -------- -------- -------- - - - ----
627270.bsv001   job.sh   aota     cq          0 RUN -    0.00B     0.00       11 Y Y Y    1
627284.bsv001   job.sh   aota     cq          0 QUE -    0.00B     0.00        0 Y Y Y    1
```


その他の実行順制御用オプションとして、`--pararell`、`--cancel-aftert`などがあります。

詳細は「NQSII 利用の手引き」の「8. ワークフロー」および`man qsub`をご参照ください。

### 2. ワークフロースクリプト

`--after`オプション等で実行順序を設定した一連のジョブをワークフロースクリプトにまとめ、`wstart`コマンドで一度にサブミットできます。ワークフロースクリプト内ではリクエスト名(ReqName)でのジョブ指定が可能です。

job_A.sh、job_B.shの順にジョブが実行されたあと、job_C.shとjob_D.shを並列で実行する場合を例にあげます。以下のようなシェルスクリプトwfl.shを作成します。

* wfl.sh
```bash
#!/bin/bash
qsub ./job_A.sh
qsub --after job_A.sh ./job_B.sh
qsub --after job_B.sh --parallel ./job_C.sh ./job_D.sh
```
リクエスト投入の際に`-N`オプションにより明示的にリクエスト名を指定しない場合、ジョブスクリプトのファイル名がリクエスト名となります。`-N`オプションでリクエスト名を指定する場合は適宜読み替えてください。

作成したスクリプトを`wstart`コマンドでワークフロージョブとして投入します。

```
$ wstart ./wfl.sh
Workflow 17_bsv001 is start.
Request 627751.bsv001 submitted to queue: cq.
Request 627752.bsv001 submitted to queue: cq.
Request 627753.bsv001 submitted to queue: cq.
Request 627754.bsv001 submitted to queue: cq.
```

ワークフロージョブ全体の状態は`wstat`コマンドで確認できます。

```
$ wstat
WFL-ID       Request Owner    Stat
------------ ------- -------- ----
17_bsv001          4 aota     RUN
```

個々のジョブの状態はqstatコマンドで確認できます。
```
$ qstat
RequestID       ReqName  UserName Queue     Pri STT S   Memory      CPU   Elapse R H M Jobs
--------------- -------- -------- -------- ---- --- - -------- -------- -------- - - - ----
627751.bsv001   job_A.sh aota     cq          0 RUN -   23.09M     0.09       35 Y Y Y    1
627752.bsv001   job_B.sh aota     cq          0 QUE -    0.00B     0.00        0 Y Y Y    1
627753.bsv001   job_C.sh aota     cq          0 QUE -    0.00B     0.00        0 Y Y Y    1
627754.bsv001   job_D.sh aota     cq          0 QUE -    0.00B     0.00        0 Y Y Y    1

$ qstat
RequestID       ReqName  UserName Queue     Pri STT S   Memory      CPU   Elapse R H M Jobs
--------------- -------- -------- -------- ---- --- - -------- -------- -------- - - - ----
627752.bsv001   job_B.sh aota     cq          0 RUN -    0.00B     0.00        8 Y Y Y    1
627753.bsv001   job_C.sh aota     cq          0 QUE -    0.00B     0.00        0 Y Y Y    1
627754.bsv001   job_D.sh aota     cq          0 QUE -    0.00B     0.00        0 Y Y Y    1

$ qstat
RequestID       ReqName  UserName Queue     Pri STT S   Memory      CPU   Elapse R H M Jobs
--------------- -------- -------- -------- ---- --- - -------- -------- -------- - - - ----
627753.bsv001   job_C.sh aota     cq          0 RUN -    0.00B     0.00        6 Y Y Y    1
627754.bsv001   job_D.sh aota     cq          0 RUN -    0.00B     0.00        6 Y Y Y    1
```

詳細は「NQSII 利用の手引き」の「8. ワークフロー」をご参照ください。

---

## GPUを使用するマルチノードジョブについて

NQSIIの仕様により、複数ノードでGPUを使用するジョブを投入する場合は、各ノードのCPUおよびGPUを占有する必要があります。
必ずジョブスクリプト内に下記の2行を記載し、各ノードの全CPU(40個)、全GPU(8個)の割当を宣言ください。

```
#PBS -l cpunum_job=40
#PBS -l gpunum_job=8
```

---

## アレイジョブについて

NQSIIでは、PBS系バッチシステムのアレイジョブと同等の機能として、パラメトリックリクエストが利用できます。下記は1 ～ 5まで2刻みでジョブを生成する場合の例です。

```
$ qsub -t 1-5:2 ./jobscript.sh
```

`PBS_ARRAY_INDEX`に相当する番号が環境変数`PBS_SUBREQNO`に格納されます。ジョブのステータス確認には`qstat -s`、`qstat -R`を使用してください。

詳細は「NQSII 利用の手引き」の「2. パラメトリックリクエストの操作」をご参照ください。
