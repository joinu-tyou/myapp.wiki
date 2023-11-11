### ①PostgresSQLでテーブルを作成する
myapp_development=# CREATE TABLE films (  
    code        char(5),  
    title       varchar(40),  
    did         integer,  
    date_prod   date,  
    kind        varchar(10),  
    len         interval hour to minute,  
    CONSTRAINT production UNIQUE(date_prod) 
); 
CREATE TABLE  
myapp_development=#  

### ②端末でbin/rails db:schema:dumpを実行する  
cb@cs-note06:\~/myapp$ bin/rails db:schema:dump   
cb@cs-note06:\~/myapp$   

### ③結果
schema.rbにはfilmsの部分が追加された。

### ④備考
スキーマダンプの設定の仕方
config/application.rbで、下記を設定をする  　
  
config.active_record.schema_format = :ruby  
config.active_record.schema_format = :sql  