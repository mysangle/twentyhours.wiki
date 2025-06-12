# SQLITE

## Database 생성

* sqlite_schema 테이블 생성
  * table과 index 정보 저장
  * type, name, tbl_name, rootpage, sql
* page 1
  * 100 byte 크기의 database header 생성
  * page 1의 경우에만 앞에 database header를 가지고 있음
  * page header

|  |Description        |Value     |
|--|-------------------|----------|
| 1|Page Type          |Table Leaf|
| 2|First Free Block   |0         |
| 2|Cell Count         |0         |
| 2|Cell Content Area  |4096      |
| 1|Fragment Free Bytes|0         |

*

