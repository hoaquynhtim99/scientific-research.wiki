# Ghi chú phát triển 4.4.02

```sql
CREATE TABLE nv4_vi_scientific_research_agencies (
  id smallint(4) unsigned NOT NULL AUTO_INCREMENT,
  title varchar(250) NOT NULL DEFAULT '',
  alias varchar(250) NOT NULL,
  description text NOT NULL,
  add_time int(11) unsigned NOT NULL DEFAULT '0',
  edit_time int(11) unsigned NOT NULL DEFAULT '0',
  weight smallint(4) unsigned NOT NULL DEFAULT '0',
  status tinyint(4) NOT NULL DEFAULT '1' COMMENT '0: Dừng, 1: Hoạt động',
  PRIMARY KEY (id),
  KEY weight (weight),
  KEY status (status),
  UNIQUE KEY alias (alias)
) ENGINE=MyISAM;

ALTER TABLE `nv4_vi_scientific_research_rows` ADD agencyid smallint(5) unsigned NOT NULL DEFAULT '0' COMMENT 'Đơn vị' AFTER `sectorid`;
ALTER TABLE `nv4_vi_scientific_research_rows` ADD INDEX `agencyid` (`agencyid`);
```
