# Welcome to the FullStack Evernote! (Tables)


## `Users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`email   `        | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at   `   | datetime  | not null
`updated_at   `   | datetime  | not null

1. index on username, unique: true
2. index on email, unique: true
3. index on session_toke, unique: true


## `Notebooks`
column name     | data type | details
----------------|-----------|-----------------------
`id  `            | integer   | not null, primary key
`user_id  `       | integer   | not null, indexed, foreign_key
`title   `        | string    | not null
`created_at   `   | datetime  | not null
`updated_at   `   | datetime  | not null

1. index on user_id

### Associations
* notebooks belongs_to user


## `Notes`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`title `          | string    | not null
`body `           | text      | 
`user_id `        | integer   | not null, indexed, foreign_key
`notebook_id `    | integer   | not null, indexed, foreign_key
`created_by   `   | author_id | not null
`updated_at   `   | datetime  | not null
`tag_id   `       | integer   | not null, indexed, unique

1. index on user_id
2. index on notebook_id

### Associations
* notes belongs_to user
* notes belongs_to notebook


## `tags`
column name     | data type | details
----------------|-----------|-----------------------
`id  `            | integer   | not null, indexed, primary key
`name   `         | string    | not null
`created_at   `   | datetime  | not null
`updated_at   `   | datetime  | not null

### Joins-Table

## `Taggings`
column name     | data type | details
----------------|-----------|-----------------------
`id  `            | integer   | not null, primary key
`note_id   `      | integer   | not null, indexed, foreign_key
`tag_id   `       | integer   | not null, indexed, foreign_key
`created_at   `   | datetime  | not null
`updated_at   `   | datetime  | not null

1. index on note_id
2. index on tag_id


### Associations
*tag_id belongs_to tag
*note_id belongs_to note


## Extra Features
* reminders, search, auto-save
* actions button?
* Do I also need anything for those extra function buttons?
* Need to somehow make it possible for users to have multiple taggings on notebooks and notes

