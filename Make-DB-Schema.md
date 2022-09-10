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
Developers can execute DB_init.sql file to set schema. <br/>

Later this schema will be replaced to Java ORM and NoSQL ORM. (not decided which ORM to use yet.) <br/>

## Development

### Relational Schema

<b>user</b> | Store Information of User 
| Field | Type | ROLE | Nullable
|-|-|-|-|
| **uuid** | INT | PK | NO 
| id | varchar(20) | UNIQUE | NO 
| pssword | varchar(200) | X | NO 
| account_uuid | varchar(20) | UNIQUE | YES 

<b>account</b> | Store Information of User Bank Account
| Field | Type | ROLE | Nullable
|-|-|-|-|
| **uuid** | INT | PK | NO 
| budget | INT | X | YES 

<b>studyGroup</b>

| Field | Type | ROLE | Nullable
|-|-|-|-|
| **uuid** | INT | PK | NO 
| groupName | varchar(20) | UNIQUE | NO 
| account_uuid | int | FK(account) | NO 
| leader_uuid | int | FK(user) | NO 

<b>studyLog</b>
| Field | Type | ROLE | Nullable
|-|-|-|-|
| **uuid** | INT | PK | NO 
| createdTime | datetime | X | NO 
| content | varchar(10000) | X | NO 
| group_uuid | varchar(20) | FK(studyGroup) | YES 

### Relations

<b>member</b>
| Field | Type | ROLE | Nullable
|-|-|-|-|
| **uuid** | INT | PK | NO 
| group_uuid | datetime | FK(group) | NO 
| user_uuid | varchar(10000) | FK(user) | NO 

<b>invitation</b>
| Field | Type | ROLE | Nullable
|-|-|-|-|
| **uuid** | INT | PK | NO 
| createdTime | datetime | X | NO 
| inviter_uuid | INT | FK(user) | NO 
| invited_uuid| INT | FK(user) | NO 
| group_uuid | INT | FK(studyGroup) | NO 


### SQL Queries

```sql
# DB_init.sql

create database if not exists FUNDY;
use FUNDY;

# Objects
create table if not exists account(
    uid int auto_increment,
    budget int,

    primary key(uid)
);

create table if not exists user (
    uid int auto_increment,
    id varchar(20) not null unique,
    password varchar(200) not null,
    account_uid int unique,

    primary key(uid),
    foreign key(account_uid) references account(uid)
);

create table if not exists studyGroup (
    uid int auto_increment,
    groupName varchar(20) not null unique,
    account_uid int not null unique,
    leader_uid int not null,

    primary key(uid),
    foreign key(account_uid) references account(uid),
    foreign key(leader_uid) references user(uid)
);

create table if not exists studyLog (
      uid int auto_increment,
      createdTime datetime not null,
      content varchar(10000) not null,
      group_uid int not null,

      primary key(uid),
      foreign key(group_uid) references studyGroup(uid)
);

# Relations
create table if not exists member (
    group_uid int not null,
    user_uid int not null,

    primary key(group_uid, user_uid),
    foreign key(group_uid) references studyGroup(uid),
    foreign key(user_uid) references user(uid)
);

create index member_idx on member (
    user_uid,
    group_uid
);

create table if not exists invitation(

    inviter_uid int not null,
    invited_uid int not null,
    group_uid int not null,
    createdTime datetime not null,

    primary key(invited_uid, group_uid),
    foreign key(group_uid) references studyGroup(uid),
    foreign key(inviter_uid) references user(uid),
    foreign key(invited_uid) references user(uid)
);

create index invitation_idx on invitation (
    group_uid,
    invited_uid
);
```

```sql
#ADD user data to user table

insert into user values(NULL, "duho", "duhoPWD", NULL);
insert into user values(NULL, "yunsu", "yunsuPWD", NULL);
insert into user values(NULL, "jagajang", "jagajangPWD", NULL);
```

## Further Development

- enhance schema
- switch some tables to NoSQL
- change DB_init.sql to SQL ORM


## Issues
- [Make SQL queries to build Schema](https://github.com/jagajang/FUNDY/issues/12)

## Reference
- [example link(Google)](http://google.com)
