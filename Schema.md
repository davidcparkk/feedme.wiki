**{{{users}}}**
|  column name    |   data type   |    details                    | 
| `id`            |   integer     |  not null, primary key        |
| username        |   string      |  not null, indexed            |
| email           |   string      |  not null, indexed, unique    |
| password_digest |   string      |  not null                     |
| session_token   |   string      |  not null, indexed, unique    |
* index on username, unique: true;
* index on session-token, unique: true;

|   |   |   |   |   |
|---|---|---|---|---|
|   |   |   |   |   |
|   |   |   |   |   |
|   |   |   |   |   |

**{{{feed}}}**
|  column name    |   data type   |    details                    | 
| id              |   integer     |  not null, primary key        |
| feed_name       |   string      |  not null                     |


`**sources**`
|  column name    |   data type   |    details                    | 
| id              |   integer     |  not null, primary key        |
| source_name     |   string      |  not null                     |
| feed_id         |   integer     |  not null, foreign key        |


`**Articles**`
| column name     |   data type   |    details                    | 
| id              |   integer     |  not null, primary key        |
| article_title   |   string      |  not null                     |
| feed_id         |   integer     |  not null, foreign key        |
| source_id       |   integer     |  not null, foreign key        |
| reads           |   integer     |  not null                     |


`**Favorites**`
| column name     |   data type   |    details                    | 
| id              |   integer     |  not null, primary key        |
| user_id         |   integer     |  not null, foreign key        |
| feed_id         |   integer     |  not null, foreign key        |
| source_id       |   integer     |  not null, foreign key        |


