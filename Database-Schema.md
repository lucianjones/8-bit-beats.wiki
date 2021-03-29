![Screenshot_2021-03-26 A Free Database Designer for Developers and Analysts](https://user-images.githubusercontent.com/63375283/112876904-12ce4680-9094-11eb-984c-e1fba2f350bf.png)


# Users

| __Column Name__ | __Data type__ | __Details__ |
|-------------|------------|------------|
|     id      | integer    | not null, primary key     |
|    username | string     | not null, unique  |
| hashedPassword | string.binary | not null, unique
| email |  string | not null, indexed, unique|
| songsId | int | foreign key |
| created_at | datetime | not null|
| updated_at | datetime | not null|



# Songs

| __Column Name__ | __Data type__ | __Details__ |
|-------------|------------|------------|
|     id      |  integer   | not null, primary key     |
|   name     |  string    | not null |
| artistId |  integer    | not null, foreign key|
| albumsId |  integer   | not null, foreign key |
| file | string | not null |
| length | numeric| not null|
| created_at | datetime | not null|



# artists

| __Column Name__ | __Data type__ | __Details__ |
|-------------|------------|------------|
|     id      |  integer   | not null, primary key     |
| name |  string    | not null|
| songsId      |  integer   | not null, foreign Key |
| albumsId | integer | not null, foreign Key |
| created_at | datetime | not null|
| updated_at | datetime | not null|


# albums

| __Column Name__ | __Data type__ | __Details__ |
|-------------|------------|------------|
|     id      |  integer   | not null, primary key  |
| name |  string | not null|
| songsId |  integer | not null, foreign key|
| artistsId | integer | not null, foreign Key |
| created_at | datetime | not null|
| updated_at | datetime | not null|

