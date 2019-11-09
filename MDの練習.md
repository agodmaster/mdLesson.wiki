# 目次(h1)
## はじめに(h2)

md記法を使うと文書を簡単にマークアップ出来ます。

>mdは便利だぞ(引用)<br>(改行)
>by先生

## リスト

### 色の三原色

* 青
* 赤
* 黄色

### 光の三原色

* 赤
* 緑
* 青
## 罫線
***
## リンク
 <https://joytas.net>
 [ジョイタスネット](https://joytas.net)

### 大切な言葉(ボルド,イダリック)

**ボルド**
***イダリック***
### 画像の埋め込み
![猫ちゃん](https://www.pakutaso.com/shared/img/thumb/kijinekoguttari171027_TP_V.jpg)
~~内結線~~

 ## ソース埋め込み(一行)
`SELECT * FROM words`

`SELECT title,body FROM words WHERE id=3`

```java
int[][] data=new int[3][];
data[0]=new int[2];
data[1]=new int[3];
data[2]=new int[4]:
data[0][0]=100;
System.out.println(data[0][0]);
```

<table>
<tr><th>2018</th><th>2019</th></tr>
<tr><th>2100</th><th>2160</th></tr>
</table>