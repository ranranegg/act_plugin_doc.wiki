# ACTプラグイン

## Visual Studioで新しいプロジェクトの作成

* 「ファイル」「新規作成」「プロジェクト」でプロジェクトを作成。
![01_project.png](01_project.png)
* テンプレートから「インストール済み」「Visual C#」「Windows クラシックデスクトップ」を選択。
* ターゲットを「.Net Framework 4」を選択。
* 「Windowsフォームコントロールライブラリ」を選択。
* プロジェクト名「FirstPlugin」
* ソリューション名「MyACTPlugin」
* 「OK」
![02_wizard.png](02_wizard.png)

## 必要なライブラリの参照設定

* 「ソリューションエクスプローラー」の「参照」を右クリックし、「参照の追加」を選択。
![03_reference.png](03_reference.png)
* 左ペインの「参照」を選択。
* 右ペイン下部の「参照」をクリック。
* PCにインストールしているACT実行ファイル(Advanced Combat Tracker.exe)を選択。
* 「OK」
![04_import_act.png](04_import_act.png)


## プラグイン用の設定

* 「ソリューションエクスプローラー」の「UserControl1.cs」を右クリックし「名前の変更」で、「UserControl1.cs」から「FirstPluginPanel.cs」に変更。確認ダイアログを「はい」
![05_rename.png](05_rename.png)

* 「ソリューションエクスプローラー」の「FirstPluginPanel.cs」の左にある折りたたみ記号をすべて展開し、メソッド「FirstPluginPanel()」ダブルクリックし編集開始。

* ファイル上部の using の行の最後に「using Advanced_Combat_Tracker;」を追加。
* 「UsrControl1」クラスに「IActPluginV1」継承を追加。
![06_setting.png](06_setting.png)
* 赤波線のクイックヒントから「インターフェイスを実装します。」をクリック。
![07_implemented.png](07_implemented.png)
* 「InitPlugin」と「DeInitPlugin」内に自動で作成されて「throw new NotImplementedException();」を削除。

## 確認用のウィンドウプロジェクトの作成

* 「ソリューションエクスプローラー」のソリューション名を右クリック。
* 「追加」「新しいプロジェクト」の選択。
![08_addproject.png](08_addproject.png)
* 「Windowsフォームアプリケーション」を選択。
* 名前「GUI」
![09_addproject.png](09_addproject.png)

## プロジェクトの参照設定

* 「GUI」プロジェクトの「参照」を右クリック。
* 「参照の追加」をクリック。
* 左ペイン「プロジェクト」を選択。
* 「FirstPlugin」にチェック。
* 「OK」
![10_refproject.png](10_refproject.png)
* 「ソリューションエクスプローラー」のソリューションを右クリックして「ソリューションのビルド」を選択。
![11_build.png](11_build.png)

## プロジェクトの合体

* メニューバーの「表示」「ツールボックス」
![12_tollbox.png](12_tollbox.png)
* 「ツールボックス」の折りたたみに「FirstPluginコンポーネント」以下から「FirstPluginPanel」を画面中央のデザイナーの中にドラッグドロップ。
![13_dock.png](13_dock.png)

## 起動

* 「ソリューションエクスプローラー」の「GUI」プロジェクトを右クリック。
* 「デバッグ」「新しいインスタンスの開始」をクリック。
![14_debug.png](14_debug.png)
* 真っ白のウィンドウが表示されたら完成(｀・ω・´)
![15_sample.png](15_sample.png)
