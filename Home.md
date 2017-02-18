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
### NSPersistentStoreCoordinator<br>

## 使う準備
①プロジェクトを作成する時に、「UseCoreData」にチェックをつける<br>
![coredata1](wiki/images/coredata1.png)
②プロジェクト内に「プロジェクト名.xcdatamodeld」というファイルが生成されており、<br>
　表示すると最下部に「AddEntity」ボタンを押下し、Entityを追加する<br>
![coredata2](wiki/images/coredata2.png)
③Attributesの+ボタンを押下し、Attributeを追加する。<br>
　追加したAttributeの型を指定する。<br>
![coredata3](wiki/images/coredata3.png)
④classのModuleを「Current Product Module」に、<br>
　Codegenを「Manual/None」に変更する。<br>
![coredata4](wiki/images/coredata4.png)
⑤Editor > Create NSManagedObject Subclass... を選択する。<br>
![coredata5](wiki/images/coredata5.png)




