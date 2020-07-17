AAICではGPUプログラムのデバッグ用に以下のGPUデバッグノードを提供しております。
* gpx001.aaic.hpcc.jp
* gpx002.aaic.hpcc.jp

GPUデバッグノードへは、インタラクティブノードからSSHクライアントソフトのエージェント転送(ForwardAgent)機能を使用してSSHログインできます。  
以下は各OSにてエージェント転送でGPUデバッグノードにログインする例です。

## OpenSSHクライアントを使用する場合

1. (必要に応じて) ターミナルからssh-agentコマンドを実行します。  
macOSや最近のLinuxデスクトップ環境ではこの項目は不要な場合があります。必要に応じて実施してください。

```
$ ssh-agent /bin/bash
```

2. ssh-addコマンドを実行し、SSH鍵を登録します。
```
$ ssh-add
(「Enter passphrase for （SSH鍵ファイル名）: 」というプロンプトが表示されますので、秘密鍵のパスフレーズを入力してください)

(登録済みの鍵情報はssh-addコマンドの-lオプションで確認できます)
$ ssh-add -l
```

3. sshコマンドの-Aオプションでエージェント転送設定を有効にして、インタラクティブノードにSSHログインします。
```
$ ssh -A svc.aaic.hpcc.jp
```

4. インタラクティブノードからデバッグノードにログインしてください。

```
$ ssh -A gpx001.aaic.hpcc.jp
```

## Windows用のSSHクライアントソフトを使用する場合

設定方法はSSHクライアントソフトによって異なります。Windows10のOpenSSHクライアントを使用する場合は、[OpenSSHクライアントを使用する場合](OpenSSHクライアントを使用する場合)を参照してください。

ここではTera Term、PuTTYとpageant.exeを組み合わせる設定手順を取り上げます。

1. http://www.putty.org/ からダウンロードページに移動し、`pageant.exe`をダウンロードして任意のディレクトリに配置してください。

2. pageant.exeを起動すると、デスクトップ右下のインジケータにアイコンが表示されます。アイコンは`隠れているインジケータを表示します`をクリックしないと表示されない場合があるので注意してください。  
インジケータのpageantアイコンをダブルクリックしてPageant Key Listウィンドウを表示します。

3. `Add Key`ボタンをクリックし、秘密鍵を選択してパスフレーズを入力します。  
登録後はPageant Key Listウィンドウに鍵情報が表示されます。

4. SSHクライアントソフトとpageant.exeを連携してインタラクティブノードにログインします。連携方法はSSHクライアントソフトによって異なります。

    * Tera Term
        1. Tera Termを起動し、ログイン先サーバとしてインタラクティブノードを指定します。

        2. SSH Authenticationウィンドウで、以下を入力して`OK`ボタンをクリックします。

            * `User Name`欄にAAICのアカウント名を入力
            * `Forward Agent`のチェックボックスにチェック
            * `Use Pagent to Log in`のチェックボックスにチェック  
(※ `Use Pagent to Log in`にチェックするとパスフレーズ入力欄はグレーアウトします。)

    * PuTTY
        1. PuTTYを起動し、ログイン先サーバとしてインタラクティブノードを指定します。

        2. ウィンドウ左のツリーで`Connection`->`SSH`->`Auth`を選択し、`Authentication parameters`欄で以下を指定して`OK`ボタンをクリックします。
            * `Allow agent forwarding`のチェックボックスにチェック
            * `Private key file for authentication:`欄で秘密鍵を指定

5. インタラクティブノードからデバッグノードにログインしてください。

```
$ ssh -A gpx001.aaic.hpcc.jp
```

