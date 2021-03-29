
![database](https://user-images.githubusercontent.com/63375283/112879689-7c038900-9097-11eb-8d45-0c15f198704d.png)


# Users

| __Column Name__ | __Data type__ | __Details__ |
|-------------|------------|------------|
|     id      | integer    | not null, primary key     |
|    username | string     | not null, unique  |
| hashedPassword | string.binary | not null, unique
| email |  string | not null, indexed, unique|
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
| created_at | datetime | not null|
| updated_at | datetime | not null|


# albums

| __Column Name__ | __Data type__ | __Details__ |
|-------------|------------|------------|
|     id      |  integer   | not null, primary key  |
| name |  string | not null|
| artistsId | integer | not null, foreign Key |
| created_at | datetime | not null|
| updated_at | datetime | not null|

