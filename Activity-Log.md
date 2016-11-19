# Database scheme

Table: activity_log

Column      | Type  | Description
------------|-------|-------------
id          | INT   | Primary key
action      | VCHAR | For example "login", "create", "edit"
message     | TEXT  | Text message of the activity. English only
metadata    | TEXT  | JSON of metadata
level       | TINYINT | Importance level of log, 0 - 255
user_id     | INT   | ID of user who do the operation
target_type | VCHAR | Target model of the operation
target_id   | INT   | Target model of the operation
created_at  | TIMESTAMP |
updated_at  | TIMESTAMP |


# HTTP routes

Activity log data can only be indexed and shown but created, modified and deleted. Only admins can view activity log

GET /admin/log

GET /admin/log/2190

# Actions

Action      | Level | Message        | Metadata
------------|-------|----------------|----------
login       | 50    | XXX logged in. | {"ip":"187.111.167.21","client":"web"}
create      | 150   |
edit        | 100   |
trash       | 150   |
restore     | 150   |
delete      | 200   |
transfer    | 150   |
like        | 50    |
comment     | 50    |