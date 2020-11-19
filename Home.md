# メンテナンス情報

##  AAIC Maintenance (2020/12/11 - 2020/12/14)

AAICをご利用の皆様、
いつもAAICをご利用いただきありがとうございます。

電気設備定期点検に伴う計画停電および定例メンテナンスのため、AAICは下記
の期間サービスを停止いたします。

サービス停止期間:
  12月11日(金) 10:00 - 12月14日(月) 17:00

上記期間中AAICにはログインできません。
AAICの各種サービスは下記の対応とさせていただきます。

NQSIIバッチサービス
  * メンテナンス前に投入されたジョブのうち、実行時間が12/11 10:00を超
    えるものは実行されません。実行時間が12/11 10:00までに収まるよう、
    明示的にelapstim_reqオプションを指定して投入してください。

  * 12/11 10:00の時点でキューイングされているNQSジョブは削除いたします。
    メンテナンス終了後に再投入をお願いいたします。

OpenStackクラウドサービス
  * 稼働中の仮想マシンインスタンスは12/11 10:00までに停止してください。

  * 12/11 10:00の時点で停止していない仮想マシンインスタンスは、
　AAICサポートにて停止いたします。

よろしくお願いいたします。

Due to planned power outage and system maintenance, AAIC system is
going to out of service during the following period.

  Fri, Dec 11 10:00 - Mon, Dec 14 17:00

You cannot login to AAIC during the above period. AAIC services are as
follows.

NQSII batch service:
  * Jobs submitted before maintenance will not run if the execution
    time exceeds 12/11 10:00. Please specify elapstim_req option
    explicitly so that the execution time will be within 12/11 10:00.

  * We will delete remaining queueing jobs at 12/11 10:00. Please
    re-submit your jobs after the maintenance over.

OpenStack cloud service:
  * Please shutdown your running Virtual Machine instances by 12/11 10:00.

  * We will shutdown remaining running Virtual Machine instances at
    12/11 10:00.


