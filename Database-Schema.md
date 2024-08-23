![MenuableDB](https://github.com/user-attachments/assets/9dc7a55f-bc63-4a43-980e-d627d9615ee2)

## _Users_
| column name | data type | details |
| --- | --- | --- |
| id  | integer | not null, primary key |
| firstName | string | not null |
| lastName | string | not null |
| username | string | not null, unique |
| password | string | not null |
| email | string | not null, unique |
| phone | string | not null |
| address | string | not null |
| points | integer |       |
| createdAt | date |     |
| updatedAt | date |     |

## _Items_
| column name | data type | details |
| --- | --- | --- |
| id  | integer | not null, primary key |
| name | string | not null |
| description | string | not null |
| onMenu | boolean | not null |
| price | decimal | not null |
| quantity | integer | not null |
| measure | string | not null |
| numRatings | integer | not null |
| stars | integer | not null |
| quantityOnHand | integer | not null |
| costPerUnit | decimal | not null |
| imageFilename | string | not null |
| createdAt | date |     |
| updatedAt | date |     |

## _Routes_
| column name | data type | details |
| --- | --- | --- |
| id  | integer | not null, primary key |
| deliveryDate | date |     |
| createdAt | date |     |
| updatedAt | date |     |

## _Orders_ 
| column name | data type | details |
| --- | --- | --- |
| id  | integer | not null, primary key |
| routeId | integer | not null |
| userId | integer | not null |
| orderDate | date |     |
| createdAt | date |     |
| updatedAt | date |     |

## _OrderItems_
| column name | data type | details |
| --- | --- | --- |
| id  | integer | not null, primary key |
| orderId | integer | not null |
| itemId | integer | not null |
| itemName | string | not null |
| itemQuantity | integer | not null |
| itemPrice | decimal | not null |
| createdAt | date |     |
| updatedAt | date |     |

## _Reviews_
| column name | data type | details |
| --- | --- | --- |
| id  | integer | not null, primary key |
| itemId | integer | not null |
| userId | integer | not null |
| content | string | not null |
| createdAt | date |     |
| updatedAt | date |     |