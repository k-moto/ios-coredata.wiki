# CoreDataについて
Core Dataは、アプリケーションのモデル階層オブジェクトを管理するためのフレームワーク。
SQLite(RDB)を簡単に利用するためのO/Rマッパーです

## 基本用語

| Core Data | RDB |
|-----------|------------|
| NSManagedObjectModel | DB |
| Entity | テーブル |
| NSManagedObject | レコード（一行） |
| Attribute | カラム（一列） |

## 関連クラス
### [NSManagedObjectModel](https://github.com/k-moto/ios-coredata-nsmanagedobjectmodel-demo)<br>
### [NSManagedObjectContext](https://github.com/k-moto/ios-coredata-nsmanagedobjectcontext-demo)<br>
### [NSManagedObject](https://github.com/k-moto/ios-coredata-nsmanagedobject-demo)<br>
### [NSRelationshipDescription](https://github.com/k-moto/ios-coredata-nsrelationshipdescription-demo)<br>
### [NSPersistentStoreCoordinator](https://github.com/k-moto/ios-coredata-nspersistentstorecoordinator-demo)<br><br>

## CoreDataを使う準備
①プロジェクトを作成する時に、「UseCoreData」にチェックをつける<br>
![coredata1](wiki/image/coredata1.png)<br><br>
②プロジェクト内に「プロジェクト名.xcdatamodeld」というファイルが生成されており、<br>
　表示すると最下部に「AddEntity」ボタンを押下し、Entityを追加する<br>
![coredata2](wiki/image/coredata2.png)<br><br>
③Attributesの+ボタンを押下し、Attributeを追加する。<br>
　追加したAttributeの型を指定する。<br>
![coredata3](wiki/image/coredata3.png)<br><br>
④classのModuleを「Current Product Module」に、<br>
　Codegenを「Manual/None」に変更する。<br>
![coredata4](wiki/image/coredata4.png)<br><br>
⑤Editor > Create NSManagedObject Subclass... を選択する。<br>
![coredata5](wiki/image/coredata5.png)<br><br>




