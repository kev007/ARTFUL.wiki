The database for the translations is structured as follows:

```MySQL
CREATE TABLE `words` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `w_id` int(11) NOT NULL,
  `word` varchar(255) CHARACTER SET utf8 COLLATE utf8_bin DEFAULT NULL,
  `freq` int(10) unsigned DEFAULT NULL,
  `language` varchar(255) CHARACTER SET utf8 COLLATE utf8_bin DEFAULT NULL,
  `year` varchar(20) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `w_id` (`w_id`),
  CONSTRAINT `words_id_fk` FOREIGN KEY (`w_id`) REFERENCES `words` (`id`)
) ENGINE=MyISAM AUTO_INCREMENT=1 DEFAULT CHARSET=utf8
```

Some sample data could look like this:

```
+----+------+-------------+------+----------+-----------+
| id | w_id | word        | freq | language | year      |
+----+------+-------------+------+----------+-----------+
|  1 |    1 | Frankreich  |  270 | deu      | 2015      |
|  2 |    1 | France      |   38 | eng-eu   | 2014      |
|  3 |    2 | England     |   87 | deu      | 2015      |
|  4 |    3 | Deutschland |   88 | deu      | 2014      |
|  5 |    3 | Germany     |   44 | eng-eu   | 2014      |
|  6 |    3 | Germania    | 2388 | ita      | 2005-2009 |
+----+------+-------------+------+----------+-----------+
```