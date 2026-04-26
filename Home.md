# Enhanced Timeline AviUtl プラグイン

拡張編集のタイムラインに対する操作を自由にカスタマイズできるプラグインです．[[リポジトリ](https://github.com/sigma-axis/aviutl_enhanced_tl)]

[ダウンロードはこちら．](https://github.com/sigma-axis/aviutl_enhanced_tl/releases) [紹介動画はこちら．](https://www.nicovideo.jp/watch/sm45190275)

- この Wiki の記述内容はバージョン **v1.00** に基づきます．


##  お願い

このプラグインを使った動画などでは，ニコニコの親作品にこのプラグインの紹介動画を登録してくれると嬉しいです．任意ではありますが，登録してくれたほうが励みになります．

- 登録 ID: `sm45190275`


##  機能紹介

以下の機能があります．各機能は設定ファイルで個別に有効化 / 無効化できます．

1.  **タイムライン移動コマンド関連**

    ショートカットキー操作でオブジェクト境界への現在フレーム移動 (編集点への移動) や，タイムラインのスクロール，BPMグリッドへの移動などができます．

    [[詳細はこちら](タイムライン移動コマンドの機能)]

    - [TLショトカ移動](https://github.com/sigma-axis/aviutl_tl_walkaround) の機能移植です．

1.  **タイムライン右クリックメニューの追加機能**

    タイムラインの右クリックメニューに一部機能を追加しています．

    [[詳細はこちら](タイムライン右クリックメニューの追加機能)]

1.  **ツールチップ**

    タイムラインの各所にツールチップを表示するようになります．

    [[詳細はこちら](ツールチップ機能)]

1.  **マウス操作のカスタマイズ機能**

    タイムラインに対するマウス入力を置き換え，新しいマウス操作も追加します．

    各種マウスボタンやホイールと Ctrl / Shift / Alt キーとの組み合わせで，マウス操作を自由に割り当てられます．

    [[詳細はこちら](マウス操作のカスタマイズ機能)]

    - [TLショトカ移動](https://github.com/sigma-axis/aviutl_tl_walkaround)，[可変幅レイヤー](https://github.com/sigma-axis/aviutl_layer_resize)，[レイヤー一括切り替え](https://github.com/sigma-axis/aviutl_toggle_layers)，[Layer Wheel 2](https://github.com/sigma-axis/aviutl_layer_wheel2) の一部機能を移植・統合・拡張したものです．

1.  **レイヤー幅を自由に調整する機能**

    タイムラインのレイヤー幅を，既存の **大・中・小** よりも細かく調整できるようになります．

    ウィンドウのドラッグ操作で調整したり，メニューコマンドに割り当てたショートカットキーで調節したりできます．

    [[詳細はこちら](レイヤー幅を自由に調整する機能)]

    - [可変幅レイヤー](https://github.com/sigma-axis/aviutl_layer_resize) の機能移植です．

##  設定方法

設定ファイル `enhanced_tl.ini` をテキストエディタで編集して設定変更します．

[[詳細はこちら](設定ファイルについて)]

##  競合情報

このプラグインは，次の 4 つのプラグインを統合し，機能追加する目標で作成しました．

1.  [TLショトカ移動](https://github.com/sigma-axis/aviutl_tl_walkaround)
1.  [レイヤー一括切り替え](https://github.com/sigma-axis/aviutl_toggle_layers)
1.  [可変幅レイヤー](https://github.com/sigma-axis/aviutl_layer_resize)
1.  [Layer Wheel 2](https://github.com/sigma-axis/aviutl_layer_wheel2)

これらのプラグインの一部機能はお互い競合寸前の状態で，これ以上機能を追加しにくい状態に陥っていました．競合を解消し，機能追加しやすい土台を作るためにも統合する必要がありました．

言い換えれば **このプラグインは以上 4 つのプラグインと競合します．** 導入の際にはこれらのプラグインは削除してください．これらのプラグインでできることは Enhanced Timeline で可能です．

##  TIPS

1.  このプラグインは AviUtl のメニューコマンドに多数のコマンドを追加します．一方でこのコマンドには， *全プラグイン合わせて* 最大で 256 個という制限があります．他のプラグインなども合わさってこの上限を超えてしまうと，本来追加されるはずのコマンドが出てこなくなります．

    この場合，[sub_menu_item](https://github.com/nazonoSAUNA/sub_menu_item) というプラグインを導入し，メニューコマンドを取捨選択することで解決できます．
