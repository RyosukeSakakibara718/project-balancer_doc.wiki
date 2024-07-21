# backendテストについて
## 基本的なルール
1. テストファイルの配置については、アプリ側と同じようなディレクリ構成に
2. 自動化されたテストが失敗した場合だけ、新しいコードを書く

## 命名規則
1. テストクラスのファイル名は Test.php で終わるようにしてください
- 例)class SomeClassTest -> SomeClassTest.php 
2. クラス名は、アッパーキャメルケースメソッド名で記載してください
- 例)class SomeClassTest -> SomeClassTest.php 
3. メソッド名は、ローワーキャメルケースで「test + テスト対象のメソッド名」で記載してください
- 例)someMethod -> testSomeMethod

## コマンド
* ファイル作成
`php artisan make:test /Http/Controllers/FooControllerTest.php`
* テスト実行(全体)
`composer test`
* テスト実行(個別)
`composer test tests/Feature//Http/Controllers/Admin/FooControllerTest.php`