### 基礎
+ レイアウト https://qiita.com/suzukiry/items/90167693f142ebb55a7d
+ 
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



### エラー対応
+ export DISPLAY=:0 https://qiita.com/bunnyhopper_isolated/items/82d3cff134aae03f39a0