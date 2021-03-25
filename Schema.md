## Users Table

| Column Name     	|   Type  	| Validations                    	|
|-----------------	|:-------:	|--------------------------------	|
| id         	        | integer 	| not null, unique, (auto index) 	|
| email 		|  string 	| not null, unique, index        	|
| password_digest 	|  string 	| not null               		|
| session_token   	|  string 	| not null, unique, index        	|
| created_at 		|  datetime 	| not null        			|
| updated_at 		|  datetime 	| not null        			|

***

## Lists Table

| Column Name  	| Type    	| Validations                    	|
|--------------	|---------	|--------------------------------	|
| id 	 	| integer 	| not null, unique, (auto index) 	|
| user_id  	| integer 	| not null, index 			|
| name      	| string 	| not null, unique, index               |
| created_at 	| datetime 	| not null        			|
| updated_at 	| datetime 	| not null        			|

***

## Tasks Table

| Column Name      	| Type     	| Validations                    	|
|------------------	|----------	|--------------------------------	|
| id 	 	   	| integer  	| not null, unique, (auto index) 	|
| list_id 		| integer 	| not null, index                	|
| title           	| string  	| not null, unique, index             	|
| description           | string    	|       	                 	|
| comments  	   	| string ARRAY  |                 			|
| status         	| char  	| not null, index                	|
| due_date         	| date  	| index                			|
| created_at 	        | datetime  	|                 			|
| updated_at            | datetime  	|                 			|

***
