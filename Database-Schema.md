[DrawSQL Diagram](https://drawsql.app/app-academy-28/diagrams/rang#)

## `Users`
| column name | data type | details |
| id | integer | not null, primary key |
| firstName | varchar(50) | not null |
| lastName | varchar(50) | not null |
| email | varchar(50) | not null, unique |
| password | bytea | not null |
| balance | decimal(20,2) |
| created_at | date | not null |
| updated_at | date | not null |

## `Groups`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| name | varchar(50) | not null |
| type | varchar(50) | not null |
| img_url | varchar(1000) |
| created_at | date | not null |
| updated_at | date | not null |

## `Expenses`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| description  | varchar(50) | not null |
| amount | decimal(20,2) | not null |
| date | date | not null |
| notes | text | not null |
| group_id | integer | not null, foreign key references `Groups` (many-to-one relationship) |
| user_id | integer | not null, foreign key references `Users` (many-to-one relationship) |
| created_at | date | not null |
| updated_at | date | not null |

## `Transactions`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| amount | decimal(20,2) | not null |
| paid | boolean |
| user_id | integer | not null, foreign key references `Users` (many-to-one relationship) |
| expense_id | integer | not null, foreign key references `Expenses` (many-to-many relationship) |
| created_at | date | not null |
| updated_at | date | not null |

## `Comments`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| content | text | not null |
| date | date | not null |
| user_id | integer | not null, foreign key references `Users` (many-to-one relationship) |
| transaction _id | integer | not null, foreign key references `Transactions` (one-to-many relationship) |
| created_at | date | not null |
| updated_at | date | not null |

## `user_groups`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key references `Users` (one-to-one relationship) |
| group_id | integer | not null, foreign key references `Groups` (one-to-one relationship) |
| created_at | date | not null |
| updated_at | date | not null |