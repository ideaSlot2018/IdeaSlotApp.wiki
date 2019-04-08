# 構成
├ Classes
   ・・・ViewController等、画面構成におけるソースを配置

├ Manager
   ・・・DB操作系

├ Model
   ・・・DB定義

├ Others
   ・・・info.plist

├ Resource
   ・・・画像、

└ UI
   ・・・画面レイアウト
     (一部ViewConrtollerで生成している)

# Classes ...画面レイアウト、ロジック

├ AppDelegate.swift
   ・・・起動時、バックグラウンド時などのアプリ状態を管理

################ 以下は後ほど説明 ###############

├ View

├ ViewController

├ Form

├ TableViewCell

└ Extension

## View ・・・画面構成の一部レイアウトのロジックを配置
WordItemView.swift
* Wordリストの構成、文字入力時の処理。

IdeaSlotPickerView.swift
* スロット画面のスロット部分、カテゴリ選択ボタン、個別スロット部分を含む。

## ViewController ・・・ViewController(画面のロジック)を配置
LeftMenuViewController.swift
* メニュー部分の構成、処理を記述。

SlideMenuViewController.swift
* メニュー部分(SlideMenuController)のオプションを定義。

WordListViewController.swift
* ワードリスト画面のロジックを記述。

CategoryListViewController.swift
* カテゴリリスト画面のロジックを記述。

IdeaListViewController.swift
* アイデアリスト画面のロジックを記述。

IdeaSlotViewController.swift
* スロット画面のロジックを記述。

IdeaDetailsViewController.swift
* アイデア詳細画面のロジックを記述。

## Form ・・・ポップアップのレイアウトやロジックを配置
### ViewController
CategoryReggisterViewController.swift
* カテゴリ登録フォームのロジックを記述。

CategoryDeleteAlertViewController.swift
* カテゴリ削除フォームのロジックを記述。

IdeaReggisterViewController.swift
* アイデア登録フォームのロジックを記述。

IdeaDeleteAlertViewController.swift
* アイデア削除フォームのロジックを記述。

### View
CategoryReggisterView.swift
* カテゴリ登録フォームのレイアウトを記述。

CategoryDeleteAlertView.swift
* カテゴリ削除フォームのレイアウトを記述。

IdeaReggisterView.swift
* アイデア登録フォームのレイアウトを記述。

IdeaDeleteAlertView.swift
* アイデア削除フォームのレイアウトを記述。

MessageView.swift
* 成功/失敗ポップアップのレイアウトを記述。

## TableViewCell ・・・各リスト画面のセルの画面レイアウトを配置
BaseTableCellView.swift
* メニューのセル構成を記述。

CategoryTableCellView.swift
* カテゴリリストのセル構成を記述。

IdeaTableCellView.swift
* アイデアリストのセル構成を記述。

## Extension


# Manager
# Model
# UI
