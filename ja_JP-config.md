## 使用法
`v.config`  
`v.config <item> <value>`  

## 内容
`<item>`には設定項目を、<value>には設定内容を指定します。  
パラメータなしで実行すると現在の設定を表示します。

## 設定項目
### prefix
コマンドプレフィクスを設定します。

例: `v.config prefix emoji.`

### lang
言語を設定します。

現在有効な言語は以下です。
- japanese
- english

例: `v.config lang japanese`

### weight
絵文字の使用用途ごとのpt数を指定します。
`<message> <new reaction> <add reaction>`の形式で指定します。  
- `<message>`はメッセージ内で使われた場合のpt  
- `<new reaction>`は新たにリアクションがつけられた場合のpt  
- `<add reaction>`はすでにつけられたリアクションがさらに押された場合のpt  

設定変更を過去の使用履歴に反映するにはv.syncを実行してください。

例: `v.config weight 10 5 3`