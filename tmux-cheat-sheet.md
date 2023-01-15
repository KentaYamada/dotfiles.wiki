# tmuxチートシート
## 仕組み
### セッション(session)
tmuxの単位
一時的に切り離したり、再接続したりできる

### ウィンドウ(window)
GUIアプリのタブのようなもの

### ペイン(pane)
作業領域
vimでいうバッファのようなもの

### それぞれの関係
```
|--session
   |--window
      |--pane
      |--pane
|--session
   |--window
      |--pane
      |--pane
   |--window
      |--pane
```

## よく使いそうなコマンド
| コマンド | 説明 |
| :--- | :--- |
| tmux new -s セッション名 | セッション名をつけてtmuxを起動 | 
| tmux a(attach) | セッション接続(最後につないでいたセッションへ接続) | 
| tmux a(attach) -t セッション名 | セッション接続 | 
| tmux switch -t セッション名 | 指定したセッションに切り替え |
| tmux kill-server | セッションをすべて終了 |
| tmux kill-session -t セッション名 | 対象のセッションを終了 |

## よく使いそうなキーマップ
default prefix: `Ctrl + b`

### セッション
| キーマップ | 説明 |
| :--- | :--- |
| prefix d  | セッションデタッチ |
| prefix s  | セッション一覧表示 |
| prefix w | セッションとウィンドウレイアウトを一覧表示 |
| prefix (  | 次のセッションへ移動|
| prefix )  | 前のセッションへ移動|
| prefix $ | セッション名変更 |

### ウィンドウ
| キーマップ | 説明 |
| :--- | :--- |
| prefix c | ウィンドウ新規作成 |
| prefix , | ウィンドウ名変更 |
| prefix & | ウィンドウを閉じる |
| prefix w | ウィンドウ一覧表示 |
| prefix n | 次のウィンドウへ移る |
| prefix p | 前のウィンドウへ移る |
| prefix 0...9 | 指定したインデックスのウィンドウへ移る |


### ペイン
| キーマップ | 説明 |
| :--- | :--- |
| prefix % | ペインを左右分割 |
| prefix " | ペインを上下に分割 |
| prefix x | カーソルのあたっているペインを破棄 |
| prefix q | ペイン番号表示 |
| prefix q 0...9 | ペイン番号へ移動 |

### その他
| キーマップ | 説明 |
| :--- | :--- |
| prefix ? | ヘルプページ表示 |

## よく使いそうなtmux コマンド
tmux command mode: `Ctrl b :`
| キーマップ | 説明 |
| :--- | :--- |
| new | セッション作成 |
| new -s mysession | セッション名をつけてセッション作成 |

## リファレンス
- [Arch Wiki](https://wiki.archlinux.jp/index.php/Tmux)
- [Tmux cheatsheet](https://tmuxcheatsheet.com/)