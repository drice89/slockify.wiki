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
|user_avatar_url|string      |not null                   |
|password_digest|string	      |not null                   |
|session_token	|string	      |not null, indexed, unique  |
|created_at	    |datetime     |not null                   |
|updated_at	    |datetime	    |not null  	                |


messages

|column name	|data type	|details|
|---	          |---	        |---	      |
|id	          |integer	  |not null, primary key|
|body	        |text	      |not null|
|author_id	  |integer	  |not null, indexed, foreign key|
|recipient_id|	integer	  |not null, indexed, foreign key|
|recipient_type |string |channel or user or group, not null, indexed, polymorphic|
|created_at	|datetime	|not null|
|updated_at	|datetime	|not null|

reactions
|column name	|data type	|details|
|---	          |---	        |---	      |
|id	          |integer	  |not null, primary key|
|body	        |text	      |not null|
|message_id| integer | not null, indexed, foreign key|
|author_id	  |integer	  |not null, indexed, foreign key|
|created_at	|datetime	|not null
|updated_at	|datetime	|not null

attachments
|column name	|data type	|details|
|---	          |---	        |---	      |
|id	          |integer	  |not null, primary key|
|attachment_url	        |text	      |not null|
|message_id| integer | not null, indexed, foreign key|
|uploader_id| integer | not null, indexed, foreign key|
|created_at	|datetime	|not null
|updated_at	|datetime	|not null

conversations
|column name	|data type	|details
|--- |--- |---
|id	          |integer	  |not null, primary key|
|name|	string	|not null, unique (would not be unique in the case of multiple workspaces)|
|description| text| allow null|
|owner_id| integer |indexed, foreign key|
|is_private?|	boolean	|not null|
|playlist_url| text | not if type == "channel"
|type| text | includes "direct_message", "group_message", or "channel"
|created_at	|datetime	|not null|
|updated_at	|datetime	|not null|


memberships
|id	          |integer	  |not null, primary key|
|--- |--- |---
|member_id|  integer	  |not null, indexed, foreign key|
|membership_id| integer |not null, indexed, polymorphic|
|membership_type|string | direct, channel, or group, not null, indexed| 


admins table?

