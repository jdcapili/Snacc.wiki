# Database Schema

## users
| Column Name     | Datatype | Details                   |
|-----------------|----------|---------------------------|
| id              | integer  | not null, primary key     |
| display_name    | string   | not null                  |
| email           | string   | not null, indexed, unique |
| password_digest | string   | not null                  |
| session_token   | string   | not null,indexed, unique  |
| created_at      | datetime | not null                  |
| updated_at      | datetime | not null                  |
* index on email, unique: true
* index on session_token, unique: true



## messages

| Column Name       | Datatype | Details                        |
|-------------------|----------|--------------------------------|
| id                | integer  | not null, primary key          |
| body              | string   | not null                       |
| author_id         | integer  | not null, indexed, foreign key |
| messageable_type  | string   | not null, indexed, foreign key |
| messageable_id    | integer  | not null, indexed, foreign key |
| created_at        | datetime | not null                       |
| updated_at        | datetime | not null                       |
* index on author_id
* index on channel_id
* author_id references users
* channel_id references channels

## channels
| Column Name       | Datatype | Details                   |
|-------------------|----------|---------------------------|
| id                | integer  | not null, primary key     |
| name              | string   | not null                  |
| creator_id        | integer  | not null, foreign key     |
| created_at        | datetime | not null                  |
| updated_at        | datetime | not null                  |
* index on workspace_id
* index on creator_id
* creator_id references to users

## dm_groups
| Column Name | Datatype | Details               |
|-------------|----------|-----------------------|
| id          | integer  | not null, primary key |
| group_name  | string   | not null              |
| creator_id  | integer  | not null, foreign key |
| created_at  | datetime | not null              |
| updated_at  | datetime | not null              |
* index on creator_id

# Joins tables

## channel-users
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| channel_id  | integer   | not null, foreign key |
| user_id     | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* index on channel_id
* index on user_id
* users can "subscribe" to multiple channels

## dm_groups-users
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| dm_group_id | integer   | not null, foreign key |
| user_id     | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* index on dm_group_id
* index on user_id
* users can be on multiple DM groups.
