`pyenv`と`pyenv-virtualenv`を使用して個人のPython環境を作成する手順です。

* pyenvを利用することで、システム（RPM）が提供していないバージョンのPython利用や複数Pythonバージョンの利用（Pythonバージョンの切り替え）が可能となります
* あわせてpyenv-virtualenvを利用することで、複数のPythonパッケージ構成の環境が利用可能となります


## 作成

1. svc.aaic.hpcc.jpへログイン

       YourPC$ ssh ${YourAccount}@svc.aaic.hpcc.jp

2. pyenv、pyenv-virtualenvをインストール

       svcXXX$ curl -L https://raw.githubusercontent.com/pyenv/pyenv-installer/master/bin/pyenv-installer | bash
       <..省略..>
          WARNING: seems you still have not added 'pyenv' to the load path.
    
       # Load pyenv automatically by adding
       # the following to ~/.bash_profile:

       export PATH="/home/${YourAccount}/.pyenv/bin:$PATH"
       eval "$(pyenv init -)"
       eval "$(pyenv virtualenv-init -)"

3. 環境変数を設定

       svcXXX$ vi ~/.bash_profile
       ＃以下をファイル末に追記します
       export PATH="/home/${YourAccount}/.pyenv/bin:$PATH"
       eval "$(pyenv init -)"
       eval "$(pyenv virtualenv-init -)"
       svcXXX$ exec $SHELL -l

4. Pythonをインストール

       svcXXX$ module purge
       svcXXX$ module list
       No Modulefiles Currently Loaded.

       インストール可能なPythonバージョンを確認
       svcXXX$ pyenv install -l | less
       Available versions:
         2.1.3
         2.2.3
       <..省略..>

       ここではPython 2.7.13をインストールします
       svcXXX$ pyenv install 2.7.13
       Downloading Python-2.7.13.tar.xz...
       -> https://www.python.org/ftp/python/2.7.13/Python-2.7.13.tar.xz
       Installing Python-2.7.13...
       Installed Python-2.7.13 to /home/${YourAccount}/.pyenv/versions/2.7.13
       svcXXX$ pyenv versions
       * system (set by /home/${YourAccount}/.pyenv/version)
         2.7.13

5. 仮想環境作成

   Python 2.7.13を使用した「my-project_py2.7.13」という名前の仮想環境を作成します。

       svcXXX$ module purge
       svcXXX$ pyenv shell 2.7.13
       svcXXX$ pyenv virtualenv 2.7.13 my-project_py2.7.13
       svcXXX$ pyenv virtualenvs
         2.7.13/envs/my-project_py2.7.13 (created from /home/${YourAccount}/.pyenv/versions/2.7.13)
         my-project_py2.7.13 (created from /home/${YourAccount}/.pyenv/versions/2.7.13)
       svcXXX$ pyenv versions
         system
       * 2.7.13 (set by PYENV_VERSION environment variable)
         2.7.13/envs/my-project_py2.7.13
         my-project_py2.7.13

## 利用
* 利用可能な仮想環境一覧を表示

      svcXXX$ pyenv virtualenvs

* 一時的に仮想環境を切り替える

      svcXXX$ pyenv shell <version>

  仮想環境を切り替え前に戻したい場合

      svcXXX$ pyenv shell --unset

* デフォルトの仮想環境を指定する

      svcXXX$ pyenv global <version>

* 特定のディレクトリ以下では特定の仮想環境を使用するよう指定する

      svcXXX$ cd MyProject
      svcXXX$ pyenv local <version>
      (<version>) svcXXX$ cd ..
      svcXXX$ 

  指定を解除したい場合

      svcXXX$ cd MyProject
      svcXXX$ pyenv local --unset

## 参考
* pyenv : https://github.com/pyenv/pyenv
* pyenv-virtualenv : https://github.com/pyenv/pyenv-virtualenv
