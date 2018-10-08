# Welcome to the FullStack Evernote! (Tables)

## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`email`           | string    | not null, indexed, unique
`created_at   `   | datetime  | not null
`updated_at   `   | datetime  | not null

## `notes`
column name     | data type | details
----------------|-----------|-----------------------
`user_id `        | string    | not null, indexed, unique
`created_by   `   | author_id | not null
`updated_at   `   | datetime  | not null
`tag_id   `       | integer   | not null, indexed, unique


* Do I also need anything for those extra function buttons?


## `notebooks`
column name     | data type | details
----------------|-----------|-----------------------
`user_id  `       | integer   | not null, indexed, unique
`created_at   `   | datetime  | not null
`updated_at   `   | datetime  | not null
`note_id   `      | text      | not null
`title   `        | string    | not null


* actions button?

## `tags`
column name     | data type | details
----------------|-----------|-----------------------
`user_id  `       | integer   | not null, indexed, unique
`tags   `         | string    | not null

* bonus: reminders, search, auto-save
