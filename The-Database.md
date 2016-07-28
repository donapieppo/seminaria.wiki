In university we have departments (here we call them organizations)

```sql
CREATE TABLE `organizations` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(255) NOT NULL,
  `description` blob DEFAULT NULL,
  PRIMARY KEY (`id`),
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

and users 

```sql
CREATE TABLE `users` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `upn` varchar(255) NOT NULL,
  `name` varchar(255) DEFAULT NULL,
  `surname` varchar(255) DEFAULT NULL,
  `email` varchar(255) DEFAULT NULL, 
  `updated_at` datetime DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `index_upn_on_users` (`upn`),
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

The main table is the **seminars** table of course... 

```sql
+-------------------+------------------+------+-----+---------+----------------+
| Field             | Type             | Null | Key | Default | Extra          |
+-------------------+------------------+------+-----+---------+----------------+
| id                | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
| user_id           | int(10) unsigned | YES  | MUL | NULL    |                |
| date              | datetime         | YES  |     | NULL    |                |
| duration          | int(3)           | YES  |     | NULL    |                |
| place_id          | int(10)          | YES  |     | NULL    |                |
| place_description | text             | YES  |     | NULL    |                |
| speaker           | varchar(250)     | YES  |     | NULL    |                |
| speaker_title     | char(20)         | YES  |     | NULL    |                |
| committee         | varchar(200)     | YES  |     | NULL    |                |
| title             | varchar(250)     | YES  |     | NULL    |                |
| abstract          | text             | YES  |     | NULL    |                |
| file              | varchar(200)     | YES  |     | NULL    |                |
| link              | varchar(250)     | YES  |     | NULL    |                |
| link_text         | varchar(255)     | YES  |     | NULL    |                |
| alert_message     | varchar(255)     | YES  |     | NULL    |                |
| alert_deadline    | datetime         | YES  |     | NULL    |                |
| serial_id         | int(10)          | YES  | MUL | NULL    |                |
| cycle_id          | int(10)          | YES  | MUL | NULL    |                |
+-------------------+------------------+------+-----+---------+----------------+
```

   * duration: minutes 
   * place_id: referals to the places table but can be also a simple string in place_description
   * speaker_title: sig/sig.ra/dott/dott.ssa in italian or mr/msr/dott or ....
   * title: 
  

