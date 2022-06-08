`ll`(`ls -alh`)で所有者とグループを確認

```sh
-rw-r--r-- 1 cookie cookie  361 May  6 04:52 Controller.php
-rw-r--r-- 1 root   root    122 Jun  1 23:27 HelloController.php
```

`artisan`コマンドでControllerを作成したときになぜか`root:root`でファイルが作られるっぽいので、以下コマンドで変更する。

```sh
sudo chown cookie:cookie <FileName>
```

そうするとVSCodeで保存ができるようになる。