## Database Schema

### `users`

| column name       	| data type 	| details                   	|
|-------------------	|-----------	|---------------------------	|
| `id`              	| integer   	| not null, primary key     	|
| `username`        	| string    	| not null, indexed         	|
| `email`           	| string    	| not null, indexed, unique 	|
| `password_digest` 	| string    	| not null                  	|
| `session_token`   	| string    	| not null, indexed, unique 	|

* index on `username, unique: true`
* index on `session-token, unique: true`



### `feeds`

| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| `id`        	| integer   	| not null, primary key 	|
| `feed_title` 	| string    	| not null              	|
| `user_id` 	| integer    	| not null, indexed, foreign key              	|

* `user_id` references `users`
* index on `user_id`


### `sources`

| column name   	| data type 	| details               	|
|---------------	|-----------	|-----------------------	|
| `id`          	| integer   	| not null, primary key 	|
| `source_title` 	| string    	| not null              	|
| `feed_id`     	| integer   	| not null, indexed, foreign key|

* `feed_id` references `feeds`
* index on `feed_id`

### `feed_sources`

| column name   	| data type 	| details               	|
|---------------	|-----------	|-----------------------	|
| `id`          	| integer   	| not null, primary key 	|
| `source_id` 	| string    	| not null              	|
| `feed_id`     	| integer   	| not null, indexed, foreign key|

* `feed_id` references `feeds`
* `source_id` references `sources`

### `articles`

| column name     	| data type 	| details               	|
|-----------------	|-----------	|-----------------------	|
| `id`            	| integer   	| not null, primary key 	|
| `article_title` 	| string    	| not null              	|
| `feed_id`       	| integer   	| not null, indexed, foreign key 	|
| `source_id`     	| integer   	| not null, indexed, foreign key 	|
| `reads`         	| integer   	| not null              	|

* `feed_id` references `feeds`
* `source_id` references `sources`
* index on `feed_id`
* index on `source_id`

### `favorites`

| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| `id`        	| integer   	| not null, primary key 	|
| `feed_id`   	| integer   	| not null, indexed, foreign key 	|
| `source_id` 	| integer   	| not null, indexed, foreign key 	|
| `user_id`   	| integer   	| not null, indexed, foreign key 	|

* `feed_id` references `feeds`
* `source_id` references `sources`
* `user_id` references `users`
* index on `feed_id`
* index on `source_id`
* index on `user_id`
