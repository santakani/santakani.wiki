Soft delete feature is used to protect unexpected content lost. If a user delete an important model by accident, he or she can still restore it. It will only be enabled on important models which are valuable and hard to recreate.

## Models Support Soft Delete

- User
- Tag
- Image
- Country
- City
- Designer
- Place

## Models Do Not Support Soft Delete

- *Translation. Cannot be deleted individually, only cascade delete by parent models. All content should be reversioned. Parent models have soft delete.
- *Reversion. Cannot be deleted individually, only cascade delete by parent models. Parent models have soft delete.
- Log. Not so important.
- Notification. Not so important.
- Comment. Not so important.