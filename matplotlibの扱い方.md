### 参考
+ レイアウト https://qiita.com/suzukiry/items/90167693f142ebb55a7d
+ 

### エラー対応
+ export DISPLAY=:0 https://qiita.com/bunnyhopper_isolated/items/82d3cff134aae03f39a0
+ 

### 日本語対応
+ 対応方法は何パターンか存在する.

+ パターン1
```
# ホストPCが持つ既存フォントを指定
import matplotlib as plt
plt.rcParams['font.family'] = 'MS Gothic' # 好きなフォントを指定
```
```
# ホストPCの対応フォント一覧を取得
import matplotlib.font_manager
print([f.name for f in matplotlib.font_manager.fontManager.ttflist])
```

+ パターン2
```
# 特殊フォントをソースファイルから読み込む
from matplotlib.font_manager import FontProperties
fp = FontProperties(fname="C:\WINDOWS\Fonts\msgothic.ttc", size=14) # 適宜, 適切なフォントソースに切り替える
plt.title("タイトル", fontproperties=fp)
```

+ パターン3
```
>$ pip install japanize_matplotlib
```
```
import matplotlib.pyplot as plt
import japanize_matplotlib # 外部ライブラリをインポートする フォントは`IPA` 
```

# 使い方

### グラフのタイトル
plt.title(str, loc='center')
+ loc='center'
+ loc='left'
+ loc='right'

### 表示範囲(定義域と値域)
+ 両軸の表示範囲を取得  
`xmin,xmax,ymin,ymax = plt.axis()`

+ 両軸の表示範囲の設定  
`plt.axis(xmin,xmax,ymin,ymax)`

+ 軸毎に範囲を設定
```
plt.xlim(xmin,xmax)
plt.ylim(ymin,ymax)
plt.xlim(xmax=10) # xminは変わらない
plt.xlim(xmin=0) # xmaxは変わらない
```

+ 軸設定
```
# 目盛り
ax = plt.gca()
ax.xaxis.set_ticks_position("bottom") # 目盛りは軸の下

# 枠と目盛りを消去
plt.axis("off")
```
