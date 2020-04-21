users

|Column Name   	|data type   	|details   	|
|---	          |---	        |---	      |
|id   	        |integer   	  |not null, primary key      |
|email          |string       |not null, indexed, unique  |
|full_name   	  |string   	  |not null   	              |
|display_name   |string   	  |allow null                 |
|title        	|string      	|allow null                	|
|user_description|text        |allow null                 |
|user_status    |string       |allow null                 |
|user_profile_url|string      |not null                   |
|password_digest|string	      |not null                   |
|session_token	|string	      |not null, indexed, unique  |
|created_at	    |datetime     |not null                   |
|updated_at	    |datetime	    |not null  	                |