# **Database Schema**

## `Users`

|Column Name|Data type|Description|
|-----------|---------|-----------|
|id      | integer | primary key, not null    |
|username|  string | not null, indexed, unique|
|email   |  string | not null, indexed |
|password_digest| string| not null|
|session_token| string| not null, indexed, unique|
|created_at| datetime | not null|
|updated_at| datetime | not null|

## `Notes`
|Column Name|Data type|Description|
|-----------|---------|-----------|
|id      | integer | primary key, not null    |
|title|  string | not null, unique|
|body   |  text |  |
|author_id| integer| foreign key, indexed, not null|
|notebook_id| integer| foreign key, indexed, not null|
|created_at| datetime | not null|
|updated_at| datetime | not null|

## `Notebooks`
|Column Name|Data type|Description|
|-----------|---------|-----------|
|id      | integer | primary key, not null    |
|title|  string | not null, unique|
|author_id| integer| foreign key, indexed, not null|
|created_at| datetime | not null|
|updated_at| datetime | not null|

## `Tags`
|Column Name|Data type|Description|
|-----------|---------|-----------|
|id      | integer | primary key, not null    |
| name |  string | not null, indexed, unique|
|created_at| datetime | not null|
|updated_at| datetime | not null|

## `Taggings`
|Column Name|Data type|Description|
|-----------|---------|-----------|
|id      | integer | primary key, not null    |
|tag_id| integer| foreign key, indexed, not null|
|note_id| integer| foreign key, indexed, not null|
|created_at| datetime | not null|
|updated_at| datetime | not null|

## `Shares`
|Column Name|Data type|Description|
|-----------|---------|-----------|
|id      | integer | primary key, not null    |
|sharee_id|  integer | foreign key, indexed, not null|
|sharer_id   |  integer | foreign key, indexed, not null|
|note_id| integer| foreign key, indexed|
|notebook_id| integer| foreign key, indexed|
|created_at| datetime | not null|
|updated_at| datetime | not null|