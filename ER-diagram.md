## ER diagram

<img width="911" height="651" alt="er-diagram" src="https://github.com/user-attachments/assets/bf134f80-c0bd-4551-b924-13cbe41eff3e" />

## Entities

### Base Entity
- **Id** : `Guid`
- **CreatedAtUtc** : `DateTimeOffset`
- **UpdatedAtUtc** : `DateTimeOffset?`

### Role
- **Name** : `string`

### User
- **FirstName** : `string`
- **LastName** : `string`
- **Email** : `string`
- **Password** : `string`
- **RoleId** : `Guid`
- **Role** : `Role`
- **Orders** : `List<Order>`

### Category
- **Name** : `string`
- **Description**: `string`
- **Status**: `CategoryStatus`
- **ImageUrl**: `string`
- **Items** : `List<Item>`

### CategoryStatus
- `active`
- `inactive`

### Item
- **Name** : `string`
- **Description** : `string`
- **Portion** : `double`
- **Price** : `decimal`
- **ImageUrl** : `string`
- **CategoryId** : `Guid`
- **Category** : `Category`
- **Orders** : `List<Order>`

### Order
- **TableCode** : `string`
- **Note** : `string`
- **CompletedAtUtc** : `DateTimeOffset?`
- **Status** : `OrderStatus`
- **UserId** : `Guid`
- **User** : `User`
- **Items** : `List<Item>`

### OrderStatus
- `accepted`
- `declined`
- `active`
- `completed`

### OrderItem
- **OrderId** : `Guid`
- **ItemId** : `Guid`