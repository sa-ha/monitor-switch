# monitor-switch

Dell P2725QE の入力ソースを切り替える小さなシェルスクリプトです。macOS では [m1ddc](https://github.com/waydabber/m1ddc)、Linux では [ddcutil](https://www.ddcutil.com/) を使います。

```bash
./monitor-switch mac     # Mac が接続されている入力へ切り替える
./monitor-switch linux   # Linux が接続されている入力へ切り替える
```

引数は「実行している端末」ではなく「切り替え先」です。Mac 上で `./monitor-switch linux` を実行すると、P2725QE が Linux 側の入力に切り替わります。

## 1. 必要なツールをインストールする

### macOS（Apple Silicon のみ）

```bash
brew install m1ddc
```

m1ddc は Intel Mac に対応していません。

### Linux（Ubuntu / Debian 系）

```bash
sudo apt install ddcutil
sudo modprobe i2c-dev
sudo usermod -aG i2c "$USER"   # 反映には再ログインが必要
```

### Linux（Arch 系: Arch Linux / CachyOS / EndeavourOS など）

```bash
sudo pacman -S ddcutil
sudo modprobe i2c-dev
sudo usermod -aG i2c "$USER"   # 反映には再ログインが必要
```

`i2c-dev` を起動時に自動で読み込むには、`echo i2c-dev | sudo tee /etc/modules-load.d/i2c-dev.conf` を実行します（`i2c-tools` パッケージが入っていれば設定済みです）。

`/dev/i2c-*` の `Permission denied` が出る場合は [i2c permissions](https://www.ddcutil.com/i2c_permissions) を参照してください。

## 2. P2725QE の入力値を確認する

VCP feature `0x60`（Input Source）に設定する値を実機で確認します。スクリプトに入っている値は一般的な参考値（DisplayPort 1 = 15、HDMI 1 = 17、USB-C = 27）で、**P2725QE 実機での確認が必要です**。

### Linux

```bash
ddcutil detect          # P2725QE が認識されているか確認する
ddcutil capabilities    # "Feature: 60 (Input Source)" の下に、このモニターが受け付ける値が一覧表示される
ddcutil getvcp 60       # 現在の入力値を表示する（例: "sl=0x0f" なら 15）
```

1. モニターに Linux の画面が表示されている状態で `ddcutil getvcp 60` を実行します。表示された値が `LINUX_INPUT` です。
2. モニターの OSD メニューで Mac 側の入力へ切り替えてから、Linux で `ddcutil getvcp 60` をもう一度実行します。表示された値が `MAC_INPUT` です。
3. 2 で応答がない場合は、`capabilities` の一覧とモニター OSD の入力名（USB-C / DP / HDMI）を照らし合わせて決めてください。

### macOS

```bash
m1ddc display list      # P2725QE が認識されているか確認する
```

m1ddc の README には載っていませんが、`get input` で現在の入力値を読める場合があります。モニターが応答しない場合は、Linux 側の `ddcutil capabilities` で調べるか、参考値を `m1ddc set input <値>` で試してください。

```bash
m1ddc get input         # 現在の入力値を表示する（応答しないモニターもある）
m1ddc set input 27      # 例: USB-C に切り替わるか試す
```

値は 10 進数で指定します（`0x0f` = 15、`0x11` = 17、`0x1b` = 27）。

## 3. スクリプト内の 2 つの値を設定する

`monitor-switch` の冒頭を、確認した値に書き換えます。m1ddc と ddcutil のどちらにも同じ 10 進数の値を渡します。

```bash
MAC_INPUT=17    # Mac が接続されている HDMI 入力
LINUX_INPUT=15  # Linux が接続されている入力
```

## 4. 実行する

```bash
./monitor-switch mac
./monitor-switch linux
```

対象は m1ddc / ddcutil が既定で選ぶディスプレイです。複数のモニターをつないでいて P2725QE 以外が選ばれる場合は、スクリプト内のコマンドに `m1ddc display <番号>` や `ddcutil --display <番号>` を付け足してください。

## 5. キーボードショートカットに登録する

以下の例では、リポジトリを `~/monitor-switch` に置いた前提で書いています。パスは環境に合わせてください。

### macOS

1. 「ショートカット」アプリの「設定」→「詳細」で「スクリプトの実行を許可」をオンにします。
2. 新規ショートカットを作り、「シェルスクリプトを実行」アクションを追加します。
3. スクリプト欄に `~/monitor-switch/monitor-switch linux` と入力します。
4. ショートカットの詳細設定で「キーボードショートカットを追加」から、任意のキーを割り当てます。
5. `mac` 用も同じ手順で作ります。

スクリプトは `/opt/homebrew/bin` を PATH に追加するので、ショートカット経由の実行でも m1ddc が見つかります。

### Linux（GNOME）

「設定」→「キーボード」→「キーボードショートカットの表示とカスタマイズ」→「カスタムショートカット」で、次のように追加します。

- 名前: `Monitor: Mac`、コマンド: `/home/<user>/monitor-switch/monitor-switch mac`
- 名前: `Monitor: Linux`、コマンド: `/home/<user>/monitor-switch/monitor-switch linux`

### Linux（Hyprland）

```ini
bind = SUPER CTRL, M, exec, ~/monitor-switch/monitor-switch mac
bind = SUPER CTRL, L, exec, ~/monitor-switch/monitor-switch linux
```
