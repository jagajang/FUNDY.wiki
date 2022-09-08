## Develop Info

### Participants
|participants|
|-|
|고성빈(Leader)|
|김혁준|
|문상영|
|권기윤|
|이윤수|
|김두호|

### Period
22.09.04 ~ ongoing

### Background

There is no DB schema before. <br/>
This job is required to make base schema and dummy data. <br/>

Developers can execute DB_init.sql file to set schema. <br/>

Later this schema will be replaced to Java ORM and NoSQL ORM. (not decided which ORM to use yet.) <br/>

## Development

### Relational Schema

TBA by 3 ppl<br/>

<b>테이블명</b>
| Key | Name | Type |
|-|-|-|
| PK | id | INT |
| | name | String |


### SQL Queries

TBA by 2 ppl

```sql
# DB_init.sql

create database FUNDY;
use FUNDY;

create table user_info (
    colname type [option],
    ...
    primary key (key_column_name)
);
```

## Further Development

- enhance schema
- switch some tables to NoSQL
- change DB_init.sql to SQL ORM


## Issues
- [Make SQL queries to build Schema](https://github.com/jagajang/FUNDY/issues/12)

## Reference
- [example link(Google)](http://google.com)
