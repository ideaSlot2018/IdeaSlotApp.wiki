## どういうアプリ？
ここはよろしく〜

## 環境構築
1. リポジトリをクローン：

    [https://github.com/ideaSlot2018/IdeaSlotApp.git](https://github.com/ideaSlot2018/IdeaSlotApp.git)

2. carthageをインストール(参照:https://qiita.com/yutat93/items/97fe9bc2bf2e97da7ec1)

    ⅰ `brew update`

    ⅱ `brew install carthage`

    ⅲ クローンしたプロジェクトのディレクトリへ移動

    ⅳ `carthage update --platform iOS --no-use-binaries`

    ⅴ `IdeaSlotApp.xcodeproj`を開く

    ⅵ `⌘ + B`でビルドし、エラーが発生しなければOK

## 使ってるリポジトリ
### UI系
* [SlideMenuControllerSwift](https://github.com/dekatotoro/SlideMenuControllerSwift)
   ・・・サイドメニューの表示、画面遷移

* [SwipeCellKit](https://github.com/SwipeCellKit/SwipeCellKit)
   ・・・TableViewCellのカスタマイズ用

* [DropDown](https://github.com/AssistoLab/DropDown)
   ・・・ドロップダウンの表示用

* [PopupWindow](https://github.com/shin8484/PopupWindow)
   ・・・ポップアップビューの表示

### DB
* [RealmSwift](https://realm.io/docs/swift/latest)
   ・・・モバイル向けDBフレームワーク