This page is for documenting the equipment management approach.

# Part 1: Migrating the old data structure from SQL to MongoDb
First part is setting up the data layer.

### Old Tems: SQL Database design
```
EquipmentType (Laptop) 
    ↓ (has properties via)
PropertyEquipmentTypeAssociation 
    ↓ (links to)
Property (CPU, RAM)
    ↓ (used in)
EquipmentDefinition (MacBook M4 24GB)
    ↓ (has values in)
EquipmentSpecifications (CPU="M4", RAM="24GB")
    ↓ (referenced by)
Equipment (SerialNumber: ABC123, TEMSID: META001) → references EquipmentDefinition
    ↓ (can have children)
Equipment (Mouse, Keyboard)
```

## MongoDb data design strategy
1. Embed Definition Data: Copy definition into equipment document for read performance
2. Maintain Definition Catalog: Keep definitions as separate documents for reusability
3. Reference Original Definition: Track which definition was used + modification flag
4. Flexible Property Storage: Use dynamic document fields for properties
5. Denormalize for Query Performance: Pre-compute common query paths (Optional but good to have)

### Work item: Migrate Equipment Management from SQL to MongoDB

AC1:
As a system administrator
I want to define equipment types with associated properties in MongoDB
So that I can categorize equipment and define which properties are relevant for each type.

```
{
  "_id": "ObjectId",
  "name": "Laptop",
  "description": "Portable computing devices",
  "parent_type_id": "ObjectId | null",  // For hierarchical types (Electronics > Computer > Laptop)
  "properties": [
    {
      "property_id": "ObjectId",
      "name": "CPU",
      "description": "Central Processing Unit",
      "data_type": "string",
      "required": true,
      "validation": {
        "type": "string",
        "max_length": 100,
        "pattern": "^[A-Za-z0-9 .-]+$"
      },
      "display_order": 1
    },
    {
      "property_id": "ObjectId",
      "name": "RAM",
      "description": "Memory capacity",
      "data_type": "number",
      "required": true,
      "validation": {
        "type": "number",
        "min": 1,
        "max": 1024,
        "unit": "GB"
      },
      "display_order": 2
    }
  ],
  "created_at": "ISODate",
  "updated_at": "ISODate",
  "created_by": "user_id",
  "is_archived": false,
  "archived_at": "ISODate | null",
  "archived_by": "user_id | null"
}
```