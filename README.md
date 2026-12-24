# PowerPlatform-PowerApps-SharePoint-HorizontalApp

スキャフォールディングしたのと同等の横向きキャンバスアプリ

SharePoint リスト `Tokujo` の項目を、一覧表示、追加、編集、削除するキャンバスアプリです。横向きのアプリと、縦向きのアプリがあります。

| 一覧 | 編集 |
| --- | --- |
| ![横向きのアプリの一覧](Images/list.png) | ![入力内容の検査](Images/edit.png) |

| 削除の確認 | 縦向きのアプリ |
| --- | --- |
| ![削除の確認](Images/delete.png) | ![縦向きのアプリの一覧](Images/phone.png) |

この 4つの画像は、見本のデータを表示する確認用のアプリで撮影しました。編集画面では、一部の項目を省いています。

## 構成

| ファイル、フォルダー | 内容 |
| --- | --- |
| [Solutions/Tokujo_1_1_0_0.zip](Solutions/Tokujo_1_1_0_0.zip) | ソリューション (アンマネージド) |
| [Solutions/src](Solutions/src) | ソリューションを展開したソース |
| [SharePoint](SharePoint) | リスト `Tokujo` と `Tokusa` のデータ |
| [CanvasApp](CanvasApp)、`Solutions` のほかの zip | 以前のバージョン |

ソリューション `Tokujo` には、次のものが含まれます。

| 種類 | 名前 | 内容 |
| --- | --- | --- |
| アプリ | `Toku` | 横向きのアプリ |
| アプリ | `Toku(phone)` | 縦向きのアプリ |
| クラウドフロー | `GetMyImage` | 画像の列 `MyImage` から、画像の URL を取得する |

## 導入

アプリとフローは、作成者のサイトのリストを参照しています。自分のサイトで使うには、接続先を変更します。

1. SharePoint サイトに、リスト `Tokujo` と `Tokusa` を作成します。列の名前と値は、[SharePoint](SharePoint) のファイルを参考にしてください。
2. [Solutions/Tokujo_1_1_0_0.zip](Solutions/Tokujo_1_1_0_0.zip) をインポートし、SharePoint の接続を選択します。
3. フロー `GetMyImage` をオンにします。
4. 2つのアプリを Power Apps Studio で開き、データソース `Tokujo` と `Tokusa` を、作成したリストに置き換えます。
5. `Toku` の `DetailScreen1` にある `Icon1` の `OnSelect` で、サイトの URL とリスト名を変更します。
6. アプリを保存し、公開します。

## 仕様

- 検索では、`Title` または `MySingleLineOfText` の先頭が、入力した文字と一致する項目を表示します。
- 次の場合は、項目の下に理由を表示し、保存できないようにします。
  - `Title` が空の場合
  - `MyNumber` または `MyCurrency` が数値でない場合
  - `MyHyperlink` が `https://` または `http://` で始まらない場合
- 削除する前に、確認のメッセージを表示します。
- 保存と削除の結果は、画面の上部に表示します。保存に失敗した場合、入力した内容は画面に残ります。
- `Toku` の詳細画面で画像のアイコンを選択すると、`MyImage` の画像を表示します。画像がない場合と、取得に失敗した場合は、その旨を画面の上部に表示します。

`MyCurrency` と `MyHyperlink` の入力欄は、`Toku` にだけあります。
