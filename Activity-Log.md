# Database scheme

Column      | Type  | Description
------------|-------|-------------
id          | INT   | Primary key
action      | VCHAR | For example "user.login", "designer.create", "place.edit"
user_id     | INT   | ID of user who do the operation
target_type | VCHAR | Target model of the operation
target_id   | INT   | Target model of the operation
message     | TEXT  | Text message of the activity. English only

# HTTP routes

Activity log data can only be indexed and shown but created, modified and deleted. Only admins can view activity log

GET /admin/log

GET /admin/log/2190

# Actions

login
create
edit
delete
transfer
receive
like
comment