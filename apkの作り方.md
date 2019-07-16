# staging

## 概要

* `Fabric Beta`で配布
* テスト中などで複数回あげる場合、`versionCode`,`versionName` は同じでよい


## apk作成

* Android Studio でsigned apk を作る。 `Build>Generate Signed Apk`を選択
* キーストアは`app/rejob-user-app-android-key.jks`
* パスワードとかエイリアスは誰かに聞いてください
* `buildType`は`release`
* `Flavor`は`staging`
* `signature version`は`v1`, `v2`両方ともチェック

## Fabric Beta で配布
* Android Studio の Fabric プラグインを使う（使ってもよい
* staging配布用の`fabric`アカウントがある。アイパスは誰かに
* `upload files`を押して、上で作った`signed apk`を選択
* `staging-group`を選択
* リリースノートは適宜書きましょう


