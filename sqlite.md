# SQLITE

## Database 파일 생성

* sqlite_schema 테이블 생성
  * table과 index 정보 저장
  * type, name, tbl_name, rootpage, sql
* page 1
  * 100 byte 크기의 database header 생성
  * page 1의 경우에만 앞에 database header를 가지고 있음
  * database header 뒤에 page header 저장

|  |Description        |Value     |
|--|-------------------|----------|
| 1|Page Type          |Table Leaf|
| 2|First Free Block   |0         |
| 2|Cell Count         |0         |
| 2|Cell Content Area  |4096      |
| 1|Fragment Free Bytes|0         |

## CREATE TABLE users (id INT PRIMARY KEY, username TEXT);

* sqlite_schema 테이블에 다음의 내용이 추가됨

| type  | name                     | tbl_name | rootpage | sql                                                    |
|-------|--------------------------|----------|----------|--------------------------------------------------------|
| table | users                    | users    |        2 | CREATE TABLE users (id INT PRIMARY KEY, username TEXT) |
| index | sqlite_autoindex_users_1 | users    |        3 |                                                        |

## INSERT INTO users VALUES (1, 'alice');

## 