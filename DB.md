#### DDL
```.sql
CREATE TABLE `item` (
  `pref_code` int(11) NOT NULL,
  `pref_name` varchar(128) NOT NULL,
  `branch_code` int(11) NOT NULL,
  `branch_name` varchar(128) NOT NULL,
  `item_code` int(11) NOT NULL,
  `item_name` varchar(128) NOT NULL,
  `classify_code` int(11) NOT NULL,
  `classify_name` varchar(128) NOT NULL,
  PRIMARY KEY (`pref_code`,`branch_code`,`item_code`,`classify_code`),
  KEY `idx_item1` (`branch_code`,`item_code`,`classify_code`),
  KEY `idx_item2` (`item_code`,`classify_code`),
  KEY `idx_item3` (`classify_code`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

#### DML
```.sql
insert into test.item (code, name, branch_code, branch_name, item_code, item_name, classify_code, classify_name) values (1, '東京', 1, '渋谷', 1, '石鹸', 1, '水洗用品');
insert into test.item (code, name, branch_code, branch_name, item_code, item_name, classify_code, classify_name) values (1, '東京', 1, '渋谷', 2, 'タオル', 1, '水洗用品');
insert into test.item (code, name, branch_code, branch_name, item_code, item_name, classify_code, classify_name) values (1, '東京', 1, '渋谷', 3, 'ハブラシ', 1, '水洗用品');
insert into test.item (code, name, branch_code, branch_name, item_code, item_name, classify_code, classify_name) values (1, '東京', 2, '八重洲', 2, 'タオル', 1, '水洗用品');
insert into test.item (code, name, branch_code, branch_name, item_code, item_name, classify_code, classify_name) values (1, '東京', 2, '八重洲', 3, 'ハブラシ', 1, '水洗用品');
insert into test.item (code, name, branch_code, branch_name, item_code, item_name, classify_code, classify_name) values (1, '東京', 2, '八重洲', 4, 'コップ', 1, '水洗用品');
insert into test.item (code, name, branch_code, branch_name, item_code, item_name, classify_code, classify_name) values (1, '東京', 2, '八重洲', 5, '箸', 2, '食器');
insert into test.item (code, name, branch_code, branch_name, item_code, item_name, classify_code, classify_name) values (1, '東京', 2, '八重洲', 6, 'スプーン', 2, '食器');
insert into test.item (code, name, branch_code, branch_name, item_code, item_name, classify_code, classify_name) values (2, '大阪', 1, '堺', 1, '石鹸', 1, '水洗用品');
insert into test.item (code, name, branch_code, branch_name, item_code, item_name, classify_code, classify_name) values (2, '大阪', 1, '堺', 2, 'タオル', 1, '水洗用品');
insert into test.item (code, name, branch_code, branch_name, item_code, item_name, classify_code, classify_name) values (2, '大阪', 1, '堺', 7, '雑誌', 3, '書籍');
insert into test.item (code, name, branch_code, branch_name, item_code, item_name, classify_code, classify_name) values (2, '大阪', 1, '堺', 8, '爪切り', 4, '日用雑貨');
```