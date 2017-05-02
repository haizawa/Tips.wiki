setup guide ubuntu 17.04

ubuntu17.04でのセットアップガイド(執筆中)

＃＃＃以下の内容はアップデート予定です＃＃＃

# ODENOSのセットアップ手順

### [前提条件]
 * ubuntu server 17.04がインストール済みであること
 * sudo を使用できるユーザであること
 * インターネットに繋がる環境(apt-getなどでライブラリを取得する為)

### [update info]
 * Redis server v=3.2.1 sha=00000000:0 malloc=jemalloc-3.6.0 bits=64 build=8ab9de078b62748e
 * java8からjava9に変更
### 0.ubuntu-desktopのインストール
 * desktop環境を入れておきます。（GUIを使用しない場合は不要）
<pre>
  $ sudo apt-get install ubuntu-desktop
</pre>


### 1.githubから odenosのcloneを取得する

<pre>
  $ git clone https://github.com/o3project/odenos.git
</pre>

[Tips] proxy設定が必要な場合は、次の設定を行うこと
<pre>
  $ git config --global http.proxy http://proxy.exsample.com:port/
</pre>

### 2.odenosディレクトリに移動し[Quick Start](https://github.com/o3project/odenos/blob/develop/doc/QUICKSTART.md)に従ってセットアップを行う。

 * ODENOSはJava上で動作する。
 * ”1. Setup” に従って redis-serverのセットアップとJavaのセットアップを行う。

### 1-1. redis-server

1. Install redis-server(version >= 2.8.4)

   ```
   $ sudo apt-get install redis-server
   ```

2. Edit the following parameters in */etc/redis/redis.conf*
   * bind 0.0.0.0
   * timeout 0
   * client-output-buffer-limit pubsub 256mb 256mb 60

3. Restart redis-server

   ```
   $ sudo service redis-server restart
   ```

### 1-2. Java Environment

1. Install java-1.9 and maven

   ```
   $ sudo add-apt-repository ppa:webupd8team/java
   $ sudo apt-get update
   $ sudo apt-get install oracle-java9-installer
   $ sudo apt-get install oracle-java9-set-default
   $ java -version
     java version "9-ea"
     Java(TM) SE Runtime Environment (build 9-ea+162)
     Java HotSpot(TM) 64-Bit Server VM (build 9-ea+162, mixed mode)
   $ javac -version
     javac 9-ea
   $ export JAVA_HOME=/usr/lib/jvm/java-9-oracle
   $ sudo apt-get install maven
   ```

### 3.ビルド
  mvn packageコマンドにてODENOSをビルドする。
<pre>
  $ mvn package
</pre>


   ```
$ mvn package
[ERROR] Error executing Maven.
[ERROR] java.lang.IllegalStateException: Unable to load cache item
[ERROR] Caused by: Unable to load cache item
[ERROR] Caused by: Could not initialize class com.google.inject.internal.cglib.core.$ReflectUtils
   ```



[Tips] meaven の proxy設定が必要な場合は、/etc/maven/settings.xml の porxyの項目を編集する

```
  <proxies>
    <!-- proxy
     | Specification for one proxy, to be used in connecting to the network.
     |
    -->
    <proxy>
      <id>optional</id>
      <active>true</active>
      <protocol>http</protocol>
      <username>proxyuser</username>
      <password>proxypass</password>
      <host>proxy.host.net</host>
      <port>80</port>
      <nonProxyHosts>local.net|some.host.com</nonProxyHosts>
    </proxy>
  </proxies>
```

### 4.ODENOSの実行と終了
<pre>
  $ ./odenos start    # ... odenos起動
  $ ./odenos stop     # ... odenos終了
  $ ./odenos restart  # ... odenos再起動
</pre>