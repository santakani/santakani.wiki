When a page is being edited by a user, it is locked and others cannot edit it at the same time.

Edit client (webpage or application) send lock request every **1 minute** to refresh lock timestamp. Only after **5 minutes** of edit lock timestamp, the page can be edit by others.

- app/EditLock.php
- resources/assets/js/views/forms/edit-form.js
- database/migrations/2016_07_24_163209_add_edit_lock.php
- related models
- related controllers
