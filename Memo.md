## RPI2上で Conexant AudioSmart® 4-Mic用のLinuxカーネルをビルド＆インストールする方法

### 事前準備
#### Micro SDカード(8GB以上）に Raspbianデスクトップ版をインストール（NOOBS可）

#### インターネット接続
 LANケーブル or Wi-Fi は問わない。ACEWANはおそらくNG.

#### ディスクスペースの確保(SDカードが８GBのとき用）

８GBのSDカードではKernelビルドに必要なディスク容量が足らないため、不要なアプリケーションを削除する

参考：[How To Free Up Some Space On Your Raspbian SD Card? Remove Wolfram & LibreOffice](http://raspi.tv/2016/how-to-free-up-some-space-on-your-raspbian-sd-card-remove-wolfram-libreoffice)

以下のコマンドで下記のアプリを削除

-  Wolfram (658 MB)
- libreoffice (253 MB)

``` bash
$ sudo apt-get purge wolfram-engine
$ sudo apt-get clean
$ sudo apt-get autoremove
$ sudo apt-get remove --purge libreoffice*
$ sudo apt-get clean
$ sudo apt-get autoremove
$ df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/root       6.1G  3.5G  2.3G  61% /
```

↑Avail 1.5G 以上ならばたぶんOK（e.g. Avail 2.3G)

### ビルドツールのインストール

``` bash
$ apt-get install git bc apt-get install git bc libncurses5-dev libncursesw5-dev
```


### Kernel ソースの入手

#### 既に **ビルド済みのソース** がある場合

$HOMEフォルダ直下に **rpi-linuxフォルダ**(1.4GB)を配置し、 後述の **インストール** から実施してください。

※ビルドの設定およびビルドは不要です.


#### インターネットから取得する場合

下記のコマンドで github.com からソースを取得します。

``` bash
$ git clone --depth 10 -n --branch cnxt-rpi-4.4.y --single-branch https://github.com/conexant/rpi-linux.git
$ KERNEL=kernel7
$ cd rpi-linux
$ git checkout
```



### ビルド設定

``` bash
$ KERNEL=kernel7
$ make bcm2709_defconfig
$ make menuconfig
```

設定画面が表示されたら下記の手順で **[ALSA for SoC audio support]** まで進む

```
[Device Drivers] => [Sound card support] => [Advanced Linux Sound Architecture] => [ALSA for SoC audio support]
```


２つにチェック(Mキーを押す）

```
[M] - Support for Smart Speaker Pi add on soundcard (USB)
[M] - Support for Smart Speaker Pi add on soundcard (I2S)
```

.config に保存で、OK→ Exit

### ビルド

``` bash
$ KERNEL=kernel7
$ make -j4 zImage modules dtbs
```

※３〜４時間かかります


### インストール

``` bash
$ KERNEL=kernel7
$ sudo make modules_install
$ sudo cp arch/arm/boot/dts/*.dtb /boot/
$ sudo cp arch/arm/boot/dts/overlays/*.dtb* /boot/overlays/
$ sudo cp arch/arm/boot/dts/overlays/README /boot/overlays/
$ sudo cp arch/arm/boot/zImage /boot/$KERNEL.img
```


### config.txt の設定
テキストエディタで/boot/config.txt を編集します。

NOOBSを使用している場合は、再起動後 <shift>キーでSafeモードにし、config.txtの設定で編集します。

下記の設定を追記します。

```
dtoverlay=rpi-cxsmartspk-usb
dtoverlay=i2s-mmap
dtparam=i2c_arm=on
program_usb_boot_mode=1
```

下記のパラメータをon → offにします。

```
dtparam=audio=off
```

### カーネルの起動と確認

いつも通りRPI2を起動します。

起動に成功したら、ターミナルで以下のコマンドを実行

``` bash
$ aplay -l
**** List of PLAYBACK Hardware Devices ****
card 0: cxsmtspkpiusb [cxsmtspk-pi-usb], device 0: System Playback cx2072x-dsp-0 []
  Subdevices: 1/1
  Subdevice #0: subdevice #0
```
card 0: cxsmtspkpiusb [cxsmtspk-pi-usb] が表示されれば成功です。



