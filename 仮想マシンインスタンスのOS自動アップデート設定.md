AAIC OpenStack環境で提供中の起動元イメージは、2019年9月13日以降、OSの自動アップデート機能がデフォルトで有効になりました。

* 自動アップデート機能が有効となった起動元イメージ
    | イメージ名              | ディストリビューション     |
    |-----------------------|------------------------|
    | CentOS-7-1907以降      | CentOS7系              |
    | Ubuntu-16.04.6-LTS以降 | Ubuntu 16.04 LTS系     |
    | Ubuntu-18.04.3-LTS以降 | Ubuntu 18.04 LTS系     |


上記バージョン以降のイメージから作成した仮想マシンインスタンスは、CentOS系、Ubuntu系とも、CRONの日次ジョブでパッケージアップデート処理が実行されます。
* アップデート対象は「セキュリティ修正パッケージ」および「バグ修正パッケージ」です。
* アップデートされた更新版パッケージに関係するサーバープロセスが稼働している場合は、サーバープロセスの再起動も自動的に行われます。
* kernelパッケージの場合は、更新版パッケージは自動的にインストールされますが、OSは自動では再起動されません。
    * 新しいkernelはOS再起動後に有効になりますので、仮想マシンにログインしてrebootコマンドを実行する等、ご都合の良いタイミングで手動操作にて仮想マシンを再起動していただき、新しいkernelに切り替えてください。


特別な理由のない場合は自動アップデート設定は有効のままにしてください。

特定のパッケージを自動アップデートの対象外に指定したい場合は、[特定パッケージのOS自動アップデート対象除外方法](#特定パッケージのOS自動アップデート対象除外方法)を参照してください。


## 2019年9月13日以前に作成された仮想マシン

2019年9月13日以前のAAIC OpenStack提供イメージから作成された既存の仮想マシンインスタンスについては、CentOS系とUbuntu系でOS自動アップデート設定が異なります。

* CentOS系
    * OS自動アップデートは未設定

* Ubuntu系
    * OS自動アップデートは設定済み、デフォルトで有効
    * アップデート対象はセキュリティ修正パッケージのみ


既存の仮想マシンインスタンスに対してOS自動アップデートを有効にする場合は、下記を実施してください。

### CentOS系

yum-cronパッケージをインストールします。
```
$ sudo yum install yum-cron
```

`/etc/yum/yum-cron.conf`ファイルを編集します。
```
$ sudo vi /etc/yum/yum-cron.conf
```

`apply_updates`を`yes`に変更します。
```
(変更前)
apply_updates = no

(変更後)
apply_updates = yes
```

インストール直後のみ、`systemctl start`コマンドでyum-cronを有効化します。
```
$ sudo systemctl start yum-cron
```
以降は再起動時に自動的にyum-cronが有効化されます。

### Ubuntu系

Ubuntu 16.04 LTS、Ubuntu 18.04 LTSはデフォルトでOSの自動アップデートが有効となっています。

アップデート対象はセキュリティ修正パッケージのみです。バグ修正パッケージもアップデート対象に含める場合は、下記を実施してください。

`/etc/apt/apt.conf.d/50unattended-upgrades`ファイルを編集します。

```
$ sudo vi /etc/apt/apt.conf.d/50unattended-upgrades
```

`"${distro_id}:${distro_codename}-updates";` の行頭の`//`を削除して有効化します。

```
(変更前)
//      "${distro_id}:${distro_codename}-updates";

(変更後)
        "${distro_id}:${distro_codename}-updates";
```


## 特定パッケージのOS自動アップデート対象除外方法

特定のパッケージを自動アップデートの対象に含めたくない場合は、アップデート対象から除外するよう設定可能です。

自動アップデート対象から除外したパッケージについても、必要に応じて手動でセキュリティアップデートを適用する等、セキュリティ対策に気をつけてください。

### CentOS系

`/etc/yum/yum-cron.conf`ファイルを編集します。

```
$ sudo vi /etc/yum/yum-cron.conf
```

`[base]`セクションに`exclude`文を追加します。下記はvim関連パッケージを自動アップデートから除外する場合の例です。

```
[base]
exclude = vim*
```

`/etc/yum/yum-cron.conf`内の除外設定は自動アップデートのみに限定されます。
手動で`yum`コマンドを実行する場合には影響しません。


### Ubuntu系

`/etc/apt/apt.conf.d/50unattended-upgrades`ファイルを編集します。

```
$ sudo vi /etc/apt/apt.conf.d/50unattended-upgrades
```

`Unattended-Upgrade::Package-Blacklist { }`内に自動アップデートから除外するパッケージを記述します。各行のパッケージ名は`"`(ダブルクォート)でくくり、行末は`;`(セミコロン)を付けてください。
下記はvim関連パッケージを自動アップデートから除外する場合の例です。

```
Unattended-Upgrade::Package-Blacklist {
      "vim";
};
```

`/etc/apt/apt.conf.d/50unattended-upgrades`内の除外設定は自動アップデートのみに限定されます。
手動で`apt`コマンド等を実行する場合には影響しません。
