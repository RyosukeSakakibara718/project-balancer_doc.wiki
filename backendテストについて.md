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

## 参考
* Laravel+TDDの基礎
`(https://laravel-tdd.doc.tacck.net/sec01_show_task_list/part_01.html#_01-%E3%83%AB%E3%83%BC%E3%83%88%E8%A8%AD%E5%AE%9A%E3%81%A8%E3%83%86%E3%82%B9%E3%83%88%E3%81%AE%E3%81%9F%E3%82%81%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%A9%E5%AE%9F%E8%A3%85)`