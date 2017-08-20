po4a
=====

## install

Vagrant で Ubuntu の仮想マシンを作ってログインする。
```sh
# garbagetown @ garbagetown in ~/Desktop/trusty [5:45:54] 
$ cat Vagrantfile 
# -*- mode: ruby -*-
# vi: set ft=ruby :

# All Vagrant configuration is done below. The "2" in Vagrant.configure
# configures the configuration version (we support older styles for
# backwards compatibility). Please don't change it unless you know what
# you're doing.
Vagrant.configure("2") do |config|
  # The most common configuration options are documented and commented below.
  # For a complete reference, please see the online documentation at
  # https://docs.vagrantup.com.

  # Every Vagrant development environment requires a box. You can search for
  # boxes at https://vagrantcloud.com/search.
  config.vm.box = "ubuntu/trusty64"
(snip)

# garbagetown @ garbagetown in ~/Desktop/trusty [5:45:58] 
$ vagrant up
(snip)

# garbagetown @ garbagetown in ~/Desktop/trusty [5:51:44] 
$ vagrant ssh
Welcome to Ubuntu 14.04.5 LTS (GNU/Linux 3.13.0-125-generic x86_64)
(snip)
```

git がないのでインストールする。
```sh
vagrant@vagrant-ubuntu-trusty-64:~$ which git

vagrant@vagrant-ubuntu-trusty-64:~$ sudo apt-get install git
(snip)
vagrant@vagrant-ubuntu-trusty-64:~$ which git
/usr/bin/git
```

po4a も apt-get でインストールできる。
```sh
vagrant@vagrant-ubuntu-trusty-64:~$ apt-cache search po4a
po4a - tools for helping translation of documentation
dl10n - Debian infrastructure and tools for localization
sisu - documents - structuring, publishing in multiple formats and search

vagrant@vagrant-ubuntu-trusty-64:~$ sudo apt-get install po4a
(snip)
vagrant@vagrant-ubuntu-trusty-64:~$ which po4a
/usr/bin/po4a
```

## clone 

playframework のドキュメントを clone して manual ディレクトリのみ追跡する。
```sh
vagrant@vagrant-ubuntu-trusty-64:~$ cd /vagrant/

/vagrant$ git clone https://github.com/playframework/playframework.git
(snip)
/vagrant$ cd playframework/
/vagrant/playframework$ git config core.sparsecheckout true
/vagrant/playframework$ touch .git/info/sparse-checkout
/vagrant/playframework$ echo documentation/manual/ > .git/info/sparse-checkout
/vagrant/playframework$ git read-tree -m -u HEAD
```

translation-project を clone する。
```sh
vagrant@vagrant-ubuntu-trusty-64:~$ cd /vagrant/

vagrant@vagrant-ubuntu-trusty-64:/vagrant$ git clone https://github.com/garbagetown/translation-project.git
(snip)
```


## po

2.3.x を checkout する。
```sh
vagrant@vagrant-ubuntu-trusty-64:/vagrant$ cd playframework/; \
> git checkout 2.3.x; \
> git branch; \
> cd /vagrant/
Checking out files: 100% (1363/1360), done.
Switched to branch '2.3.x'
Your branch is up-to-date with 'origin/2.3.x'.
* 2.3.x
  2.4.x
  2.5.x
  2.6.x
  master
```

po 用ブランチを作る。
```sh
vagrant@vagrant-ubuntu-trusty-64:/vagrant$ cd translation-project/; \
> git checkout 2.3.x; \
> git checkout -b 2.3.x.po; \
> git branch; \
> cd /vagrant/
vagrant@vagrant-ubuntu-trusty-64:/vagrant$ cd translation-project/; git checkout 2.3.x; git checkout -b 2.3.x.po; git branch; cd /vagrant/
Branch 2.3.x set up to track remote branch 2.3.x from origin.
Switched to a new branch '2.3.x'
Switched to a new branch '2.3.x.po'
  2.3.x
* 2.3.x.po
  2.4.x
```

po ディレクトリを作成
```sh
vagrant@vagrant-ubuntu-trusty-64:/vagrant$ find playframework/documentation/manual/ -type d | \
> grep -v "\/code" | \
> grep -v "\/java8code" | \
> grep -v "\/images" | \
> sed "s/playframework\/documentation\/manual\///g" | \
> xargs -i mkdir -p translation-project/po/{}
```

po ファイルを作成
```sh
vagrant@vagrant-ubuntu-trusty-64:/vagrant$ find playframework/documentation/ -name "*.md" | \
> sed "s/playframework\/documentation\/manual\///g" | \
> xargs -i \
> po4a-updatepo -f text -o markdown -M UTF-8 \
> -m playframework/documentation/manual/{} \
> -p translation-project/po/{}_ja.po

vagrant@vagrant-ubuntu-trusty-64:/vagrant$ find playframework/documentation/manual/ -name "*.md" | wc -l
185

vagrant@vagrant-ubuntu-trusty-64:/vagrant$ find translation-project/po/ -name "*.po" | wc -l
185
```

コミット
```sh
vagrant@vagrant-ubuntu-trusty-64:/vagrant$ cd translation-project/

vagrant@vagrant-ubuntu-trusty-64:/vagrant/translation-project$ git status
On branch 2.3.x.po
Untracked files:
  (use "git add <file>..." to include in what will be committed)

	po/

nothing added to commit but untracked files present (use "git add" to track)

vagrant@vagrant-ubuntu-trusty-64:/vagrant/translation-project$ git add po/
vagrant@vagrant-ubuntu-trusty-64:/vagrant/translation-project$ git commit -m "add po"
[2.3.x.po 70ae27d] add po
 185 files changed, 53494 insertions(+)
(snip)
```

本来はここで翻訳作業を行う。

後手になってしまったので、断面を揃えるためにいろいろやることがある。

- [ ] 2.3.x の翻訳から po ファイルを作る
- [ ] 2.4.x の翻訳から po ファイルを作る
- [ ] 2.4.x の po ファイルから 2.3.x に backport する


## 2.4.x backport

2.4.x を checkout する。
```sh
vagrant@vagrant-ubuntu-trusty-64:/vagrant/translation-project$ cd /vagrant/playframework/

vagrant@vagrant-ubuntu-trusty-64:/vagrant/playframework$ git branch
* 2.3.x
  2.4.x
  2.5.x
  2.6.x
  master

vagrant@vagrant-ubuntu-trusty-64:/vagrant/playframework$ git checkout 2.4.x
Switched to branch '2.4.x'
Your branch is up-to-date with 'origin/2.4.x'.

vagrant@vagrant-ubuntu-trusty-64:/vagrant/playframework$ git pull origin 2.4.x
From https://github.com/playframework/playframework
 * branch            2.4.x      -> FETCH_HEAD
Already up-to-date.
```

2.4.x の翻訳ファイルから po ファイルを作成する。
```sh
vagrant@vagrant-ubuntu-trusty-64:/vagrant/playframework$ cd /vagrant/translation-project/

vagrant@vagrant-ubuntu-trusty-64:/vagrant/translation-project$ git branch
  2.3.x
* 2.3.x.po
  2.4.x

vagrant@vagrant-ubuntu-trusty-64:/vagrant/translation-project$ git checkout 2.4.x
Switched to branch '2.4.x'
Your branch is ahead of 'origin/2.4.x' by 40 commits.
  (use "git push" to publish your local commits)

vagrant@vagrant-ubuntu-trusty-64:/vagrant/translation-project$ git config --list | grep upstream
remote.upstream.url=https://github.com/playframework-ja/translation-project.git
remote.upstream.fetch=+refs/heads/*:refs/remotes/upstream/*

vagrant@vagrant-ubuntu-trusty-64:/vagrant/translation-project$ git pull upstream 2.4.x
From https://github.com/playframework-ja/translation-project
 * branch            2.4.x      -> FETCH_HEAD
Already up-to-date.

vagrant@vagrant-ubuntu-trusty-64:/vagrant/translation-project$ git checkout -b 2.4.x.po
Switched to a new branch '2.4.x.po'
```

po ディレクトリを作る。
```sh
vagrant@vagrant-ubuntu-trusty-64:/vagrant/translation-project$ find manual/ -type d | grep -v code | grep -v images | sed "s/manual\///g" | xargs -i mkdir -p po/{}
```

既存の翻訳ファイルから po ファイルを作る準備をする。

- 既存ファイルからコメントアウトを削除したファイルを作って
- playframework リポジトリの原文ファイルから
- po 化する

既存の翻訳ファイルからコメントアウトを除去したファイルを出力する。複数回 `sed` するため `xargs` ではなく `for` する。念のため `.bak` を作っておく。
```sh
vagrant@vagrant-ubuntu-trusty-64:/vagrant/translation-project$ for md in $(find manual/ -name "*.md"); do \
> sed -i'.bak' 's/<!---/!!---/' ${md}; \
> sed -i '/<!--/,/-->/d' ${md}; \
> sed -i 's/!!---/<!---/' ${md}; \
> done
```

`bak` にバックアップされ、`md` からコメントアウトが除去される。
```sh
vagrant@vagrant-ubuntu-trusty-64:/vagrant/translation-project$ git status | grep -B 4 manual/Home.md
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   manual/Home.md
--

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	manual/Home.md.bak

vagrant@vagrant-ubuntu-trusty-64:/vagrant/translation-project$ git diff manual/Home.md | head -10
diff --git a/manual/Home.md b/manual/Home.md
index 8000934..e7af6d8 100644
--- a/manual/Home.md
+++ b/manual/Home.md
@@ -1,24 +1,10 @@
 <!--- Copyright (C) 2009-2015 Typesafe Inc. <http://www.typesafe.com> -->
-<!--
-# Play %PLAY_VERSION% documentation
--->
 # Play %PLAY_VERSION% ドキュメント
```

この状態で

- `-m` 原文ファイル
- `-l` 翻訳ファイル
- `-p` po ファイル

を指定して `po4a-gettextize` する。

```sh
vagrant@vagrant-ubuntu-trusty-64:/vagrant/translation-project$ cd /vagrant/

vagrant@vagrant-ubuntu-trusty-64:/vagrant/translation-project$ find playframework/documentation/ -name "*.md" | \
> sed 's/playframework\/documentation\/manual/g' | \
> xargs -i \
> po4a-gettextize -f text -o markdown -M UTF-8 \
> -m playframework/documentation/manual/{} \
> -l translation-project/manual/{} \
> -p translation-project/po/{}.po
```

死んだ...
```sh
po4a gettextization: Structure disparity between original and translated files:
msgid (at playframework/documentation/manual//detailedTopics/build/SBTCookbook.md:135) is of type 'Bullet: ' * '' while
msgstr (at translation-project/manual//detailedTopics/build/SBTCookbook.md:135) is of type 'Bullet: '* ''.
Original text: `UpdateLogging.Quiet` only displays errors
Translated text: `UpdateLogging.Quiet` はエラーのみ表示します
(result so far dumped to gettextization.failed.po)
The gettextization failed (once again). Don't give up, gettextizing is a subtle art, but this is only needed once to convert a project to the gorgeous luxus offered by po4a to 
translators.
Please refer to the po4a(7) documentation, the section "HOWTO convert a pre-existing translation to po4a?" contains several hints to help you in your task
xargs: po4a-gettextize: exited with status 255; aborting
vagrant@vagrant-ubuntu-trusty-64:/vagrant$ git status
fatal: Not a git repository (or any parent up to mount point /vagrant)
Stopping at filesystem boundary (GIT_DISCOVERY_ACROSS_FILESYSTEM not set).
```