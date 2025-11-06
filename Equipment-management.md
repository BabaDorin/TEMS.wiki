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
EquipmentDefinition (MacBook Pro M4)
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

### Work item: Migrate Equipment Management from SQL to MongoDB

AC1:
As a system administrator
I want to define equipment types with associated properties in MongoDB
So that I can categorize equipment and define which properties are relevant for each type.

Collection: `equipment_properties`
```
```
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
```

Collection: `equipment_types`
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

Indexes:
- name (unique, text index for search)
- is_archived (for filtering active types)
- parent_type_id (for hierarchical queries)

Validation Rules:
- TemsId must be unique among non-archived types
- Each property must have unique property_id within the document
- Data types for properties: string, number, boolean, date, enum

### Work item: Implement Equipment Definition Catalog Collection

Acceptance criteria:
As a system administrator
I want to create reusable equipment definitions (make & model templates)
So that I can quickly instantiate equipment with predefined specifications

Collection Name: `equipment_definitions`

```
{
  "_id": "ObjectId",
  "name": "Apple MacBook Pro M4 24GB",
  "short_name": "MBP M4 24GB",
  "equipment_type_id": "ObjectId",
  "equipment_type_name": "Laptop",  // Denormalized for query performance
  "manufacturer": "Apple",
  "model": "MacBook Pro M4",
  "specifications": {
    "CPU": {
      "value": "Apple M4",
      "data_type": "string",
      "property_id": "ObjectId"
    },
    "RAM": {
      "value": 24,
      "data_type": "number",
      "unit": "GB",
      "property_id": "ObjectId"
    },
    "Storage": {
      "value": 512,
      "data_type": "number",
      "unit": "GB",
      "property_id": "ObjectId"
    },
    "Screen Size": {
      "value": 16,
      "data_type": "number",
      "unit": "inches",
      "property_id": "ObjectId"
    }
  },
  "usage_count": 150,  // Denormalized counter for analytics
  "description": "Latest generation MacBook Pro with M4 chip",
  "notes": "Standard configuration for development teams",
  "tags": ["laptop", "apple", "development", "high-performance"],
  "created_at": "ISODate",
  "updated_at": "ISODate",
  "created_by": "user_id",
  "is_archived": false,
  "archived_at": "ISODate | null",
  "archived_by": "user_id | null"
}
```
Indexes:
- equipment_type_id (for filtering by type)
- name (text index for search)
- tags (multikey index for tag-based search)
- is_archived (for filtering active definitions)
- Compound: {equipment_type_id: 1, is_archived: 1} (common query pattern)

Benefits:
- Self-contained document with all definition data
- Fast lookups without joins
- Flexible property structure (any property can be added)
- Search-optimized with text indexes on name and tags

### Work item: Implement Equipment Instance Collection with Embedded Definitions
Acceptance criteria:
As a system administrator
I want to create equipment instances that embed their definition data
So that I can query equipment efficiently without joins and allow per-instance customization

Collection Name: equipments

```
{
  "_id": "ObjectId",
  "serial_number": "ABC123XYZ",
  "asset_tag": "LAPTOP-2024-001",
  "status": "active",  // active, in_maintenance, retired, lost, stolen
  
  // Reference to original definition
  "definition": {
    "definition_id": "ObjectId",  // Original definition reference
    "is_customized": false,  // Flag indicating if specs were modified
    "snapshot_at": "ISODate",  // When definition was copied
    
    // Embedded definition data (snapshot)
    "name": "Apple MacBook Pro M4 24GB",
    "equipment_type_id": "ObjectId",
    "equipment_type_name": "Laptop",
    "manufacturer": "Apple",
    "model": "MacBook Pro M4",
    
    "specifications": {
      "CPU": {
        "value": "Apple M4",
        "data_type": "string",
        "property_id": "ObjectId"
      },
      "RAM": {
        "value": 24,
        "data_type": "number",
        "unit": "GB",
        "property_id": "ObjectId"
      },
      "Storage": {
        "value": 512,
        "data_type": "number",
        "unit": "GB",
        "property_id": "ObjectId"
      }
    }
  },
  
  // Custom metadata for this specific equipment instance
  "purchase_info": {
    "purchase_date": "ISODate",
    "purchase_price": 2499.00,
    "currency": "USD",
    "vendor": "Apple Store",
    "warranty_expiry": "ISODate"
  },
  
  "location": {
    "building": "HQ",
    "room": "3-215",
    "desk": "A12"
  },
  
  "assignment": {
    "assigned_to_user_id": "ObjectId | null",
    "assigned_to_name": "John Doe",  // Denormalized
    "assigned_at": "ISODate",
    "assignment_type": "permanent"  // permanent, temporary, pool
  },
  
  // Parent-child relationships for composite equipment
  "parent_equipment_id": "ObjectId | null",  // e.g., this mouse belongs to a laptop
  "child_equipment_ids": ["ObjectId", "ObjectId"],  // e.g., laptop has mouse and keyboard
  
  "notes": "Additional configuration notes",
  "maintenance_history": [
    {
      "date": "ISODate",
      "type": "repair",
      "description": "Screen replacement",
      "performed_by": "user_id",
      "cost": 350.00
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

Indexes:
* serial_number (unique)
* asset_tag (unique)
* definition.definition_id (to find all equipment from a definition)
* definition.equipment_type_id (to find all equipment of a type)
* status (for filtering by status)
* assignment.assigned_to_user_id (to find user's equipment)
* parent_equipment_id (for hierarchical queries)
* Compound: {definition.equipment_type_id: 1, status: 1} (common query)
* Text index on: serial_number, asset_tag, definition.name, notes
* Wildcard index: definition.specifications.$** (for property-based queries)

Benefits:
* No Joins Required: All equipment data in one document
* Flexible Property Search: Query by any specification using wildcard index
* Per-Instance Customization: User can modify specs, flagged with is_customized
* Definition Tracking: Can still find which original definition was used
* Fast Reads: ~10ms response even with 10M documents (with proper indexes)
* Parent-Child Support: Efficient hierarchical queries

### Work item: Implement Property Catalog Collection

Acceptance criteria
As a system administrator
I want to maintain a centralized catalog of reusable properties
So that I can quickly select existing properties when defining equipment types and ensure consistency across the system

Collection Name: `properties`

```
{
  "_id": "ObjectId",
  "name": "CPU",
  "description": "Central Processing Unit model and specifications",
  "data_type": "string",
  "category": "hardware",
  "default_validation": {
    "type": "string",
    "max_length": 100,
    "pattern": "^[A-Za-z0-9 .-]+$",
    "allow_null": false
  },
  "enum_values": [],
  "unit": null,
  "created_at": "ISODate",
  "updated_at": "ISODate",
  "created_by": "user_id"
}
```

Field Descriptions:
* name: Property display name (e.g., "CPU", "RAM", "Screen Size")
* description: Brief explanation of what this property represents
* data_type: One of: string, number, boolean, date, enum
* category: Optional grouping (e.g., "hardware", "software", "warranty", "physical")
* default_validation: Suggested validation rules (can be overridden per equipment type)
* enum_values: Array of allowed values (only populated when data_type is "enum")
* unit: Unit of measurement for number types (e.g., "GB", "inches", "Hz", "DPI")

Example documents
```
// Text property
{
  "_id": "ObjectId(...)",
  "name": "CPU",
  "description": "Central Processing Unit",
  "data_type": "string",
  "category": "hardware",
  "default_validation": {
    "type": "string",
    "max_length": 100,
    "allow_null": false
  },
  "enum_values": [],
  "unit": null,
  "created_at": "2024-01-15T10:00:00Z",
  "created_by": "admin_user_id"
}

// Number property with unit
{
  "_id": "ObjectId(...)",
  "name": "RAM",
  "description": "Memory capacity",
  "data_type": "number",
  "category": "hardware",
  "default_validation": {
    "type": "number",
    "min": 1,
    "max": 1024,
    "allow_null": false
  },
  "enum_values": [],
  "unit": "GB",
  "created_at": "2024-01-15T10:00:00Z",
  "created_by": "admin_user_id"
}

// Enum property
{
  "_id": "ObjectId(...)",
  "name": "Condition",
  "description": "Physical condition of equipment",
  "data_type": "enum",
  "category": "physical",
  "default_validation": {
    "type": "enum",
    "allow_null": false
  },
  "enum_values": ["New", "Excellent", "Good", "Fair", "Poor"],
  "unit": null,
  "created_at": "2024-01-15T10:00:00Z",
  "created_by": "admin_user_id"
}

// Boolean property
{
  "_id": "ObjectId(...)",
  "name": "Touchscreen",
  "description": "Has touchscreen capability",
  "data_type": "boolean",
  "category": "hardware",
  "default_validation": {
    "type": "boolean",
    "allow_null": false
  },
  "enum_values": [],
  "unit": null,
  "created_at": "2024-01-15T10:00:00Z",
  "created_by": "admin_user_id"
}
```

Indexes:
* name (unique text index for searching and preventing duplicates)
* category (for filtering in dropdowns)

Use Cases:
* Dropdown Population: When creating an equipment type, show all properties grouped by category
* Auto-suggest: As user types property name, suggest existing properties
* Consistency: Prevent duplicate properties with different names (e.g., "RAM" vs "Memory")
* Reusability: Use same property across multiple equipment types (RAM for laptops, desktops, servers)

Validation Rules:
* Property name must be unique (case-insensitive)
* Valid data_types: string, number, boolean, date, enum
* If data_type is enum, enum_values array must not be empty
* Unit is optional and only relevant for number type

Benefits:
* Simple, focused design for dropdown population
* Fast lookups for property selection
* Ensures naming consistency across equipment types
* Easy to maintain and extend


### Implementation notes


<details>
<summary>Implementation guide from Claude Sonnet</summary>
Equipment Management Module - Implementation Guide
Phase 1: Project Structure Setup
1.1 Create Module Structure
Create the following directory structure under /Modules:``` 
Modules/
└── Equipment/
    ├── Tems.Equipment.Contract/
    ├── Tems.Equipment.Application/
    ├── Tems.Equipment.Infrastructure/
    └── Tems.Equipment.API/
```

1.2 Create Project Files
Create .csproj files for each layer:
Tems.Equipment.Contract.csproj``` xml
<Project Sdk="Microsoft.NET.Sdk">
    <PropertyGroup>
        <TargetFramework>net9.0</TargetFramework>
        <Nullable>enable</Nullable>
    </PropertyGroup>
    <ItemGroup>
        <PackageReference Include="MediatR" Version="12.4.1" />
    </ItemGroup>
</Project>
```

Tems.Equipment.Application.csproj``` xml
<Project Sdk="Microsoft.NET.Sdk">
    <PropertyGroup>
        <TargetFramework>net9.0</TargetFramework>
        <Nullable>enable</Nullable>
    </PropertyGroup>
    <ItemGroup>
        <ProjectReference Include="..\Tems.Equipment.Contract\Tems.Equipment.Contract.csproj" />
    </ItemGroup>
    <ItemGroup>
        <PackageReference Include="MediatR" Version="12.4.1" />
        <PackageReference Include="FluentValidation" Version="11.9.0" />
    </ItemGroup>
</Project>
```

Tems.Equipment.Infrastructure.csproj``` xml
<Project Sdk="Microsoft.NET.Sdk">
    <PropertyGroup>
        <TargetFramework>net9.0</TargetFramework>
        <Nullable>enable</Nullable>
    </PropertyGroup>
    <ItemGroup>
        <ProjectReference Include="..\Tems.Equipment.Application\Tems.Equipment.Application.csproj" />
        <ProjectReference Include="..\..\..\Tems.Common\Tems.Common.csproj" />
    </ItemGroup>
    <ItemGroup>
        <PackageReference Include="MongoDB.Driver" Version="2.28.0" />
    </ItemGroup>
</Project>
```

Tems.Equipment.API.csproj``` xml
<Project Sdk="Microsoft.NET.Sdk">
    <PropertyGroup>
        <TargetFramework>net9.0</TargetFramework>
        <Nullable>enable</Nullable>
    </PropertyGroup>
    <ItemGroup>
        <ProjectReference Include="..\Tems.Equipment.Infrastructure\Tems.Equipment.Infrastructure.csproj" />
    </ItemGroup>
    <ItemGroup>
        <PackageReference Include="FastEndpoints" Version="5.30.0" />
        <PackageReference Include="MediatR" Version="12.4.1" />
    </ItemGroup>
</Project>
```

1.3 Update Solution File
Add the new projects to Tems.sln
 
Phase 2: Infrastructure Layer - MongoDB Entities
2.1 Create MongoDB Entities
Create under Tems.Equipment.Infrastructure/Persistence/Entities/:
PropertyEntity.cs``` csharp
using MongoDB.Bson;
using MongoDB.Bson.Serialization.Attributes;

namespace Tems.Equipment.Infrastructure.Persistence.Entities;

public class PropertyEntity
{
    [BsonId]
    [BsonRepresentation(BsonType.ObjectId)]
    public string Id { get; set; } = ObjectId.GenerateNewId().ToString();
    
    [BsonElement("name")]
    public string Name { get; set; } = string.Empty;
    
    [BsonElement("description")]
    public string? Description { get; set; }
    
    [BsonElement("data_type")]
    public string DataType { get; set; } = string.Empty;
    
    [BsonElement("category")]
    public string? Category { get; set; }
    
    [BsonElement("default_validation")]
    public ValidationRules? DefaultValidation { get; set; }
    
    [BsonElement("enum_values")]
    public List<string> EnumValues { get; set; } = new();
    
    [BsonElement("unit")]
    public string? Unit { get; set; }
    
    [BsonElement("created_at")]
    public DateTime CreatedAt { get; set; }
    
    [BsonElement("updated_at")]
    public DateTime UpdatedAt { get; set; }
    
    [BsonElement("created_by")]
    public string CreatedBy { get; set; } = string.Empty;
}

public class ValidationRules
{
    [BsonElement("type")]
    public string Type { get; set; } = string.Empty;
    
    [BsonElement("max_length")]
    public int? MaxLength { get; set; }
    
    [BsonElement("min")]
    public double? Min { get; set; }
    
    [BsonElement("max")]
    public double? Max { get; set; }
    
    [BsonElement("pattern")]
    public string? Pattern { get; set; }
    
    [BsonElement("allow_null")]
    public bool AllowNull { get; set; }
}
```

EquipmentTypeEntity.cs``` csharp
using MongoDB.Bson;
using MongoDB.Bson.Serialization.Attributes;

namespace Tems.Equipment.Infrastructure.Persistence.Entities;

public class EquipmentTypeEntity
{
    [BsonId]
    [BsonRepresentation(BsonType.ObjectId)]
    public string Id { get; set; } = ObjectId.GenerateNewId().ToString();
    
    [BsonElement("name")]
    public string Name { get; set; } = string.Empty;
    
    [BsonElement("description")]
    public string? Description { get; set; }
    
    [BsonElement("parent_type_id")]
    [BsonRepresentation(BsonType.ObjectId)]
    public string? ParentTypeId { get; set; }
    
    [BsonElement("properties")]
    public List<EquipmentTypeProperty> Properties { get; set; } = new();
    
    [BsonElement("created_at")]
    public DateTime CreatedAt { get; set; }
    
    [BsonElement("updated_at")]
    public DateTime UpdatedAt { get; set; }
    
    [BsonElement("created_by")]
    public string CreatedBy { get; set; } = string.Empty;
    
    [BsonElement("is_archived")]
    public bool IsArchived { get; set; }
    
    [BsonElement("archived_at")]
    public DateTime? ArchivedAt { get; set; }
    
    [BsonElement("archived_by")]
    public string? ArchivedBy { get; set; }
}

public class EquipmentTypeProperty
{
    [BsonElement("property_id")]
    [BsonRepresentation(BsonType.ObjectId)]
    public string PropertyId { get; set; } = string.Empty;
    
    [BsonElement("name")]
    public string Name { get; set; } = string.Empty;
    
    [BsonElement("description")]
    public string? Description { get; set; }
    
    [BsonElement("data_type")]
    public string DataType { get; set; } = string.Empty;
    
    [BsonElement("required")]
    public bool Required { get; set; }
    
    [BsonElement("validation")]
    public ValidationRules? Validation { get; set; }
    
    [BsonElement("display_order")]
    public int DisplayOrder { get; set; }
}
```

EquipmentDefinitionEntity.cs``` csharp
using MongoDB.Bson;
using MongoDB.Bson.Serialization.Attributes;

namespace Tems.Equipment.Infrastructure.Persistence.Entities;

public class EquipmentDefinitionEntity
{
    [BsonId]
    [BsonRepresentation(BsonType.ObjectId)]
    public string Id { get; set; } = ObjectId.GenerateNewId().ToString();
    
    [BsonElement("name")]
    public string Name { get; set; } = string.Empty;
    
    [BsonElement("short_name")]
    public string? ShortName { get; set; }
    
    [BsonElement("equipment_type_id")]
    [BsonRepresentation(BsonType.ObjectId)]
    public string EquipmentTypeId { get; set; } = string.Empty;
    
    [BsonElement("equipment_type_name")]
    public string EquipmentTypeName { get; set; } = string.Empty;
    
    [BsonElement("manufacturer")]
    public string? Manufacturer { get; set; }
    
    [BsonElement("model")]
    public string? Model { get; set; }
    
    [BsonElement("specifications")]
    public Dictionary<string, SpecificationValue> Specifications { get; set; } = new();
    
    [BsonElement("usage_count")]
    public int UsageCount { get; set; }
    
    [BsonElement("description")]
    public string? Description { get; set; }
    
    [BsonElement("notes")]
    public string? Notes { get; set; }
    
    [BsonElement("tags")]
    public List<string> Tags { get; set; } = new();
    
    [BsonElement("created_at")]
    public DateTime CreatedAt { get; set; }
    
    [BsonElement("updated_at")]
    public DateTime UpdatedAt { get; set; }
    
    [BsonElement("created_by")]
    public string CreatedBy { get; set; } = string.Empty;
    
    [BsonElement("is_archived")]
    public bool IsArchived { get; set; }
    
    [BsonElement("archived_at")]
    public DateTime? ArchivedAt { get; set; }
    
    [BsonElement("archived_by")]
    public string? ArchivedBy { get; set; }
}

public class SpecificationValue
{
    [BsonElement("value")]
    public object Value { get; set; } = null!;
    
    [BsonElement("data_type")]
    public string DataType { get; set; } = string.Empty;
    
    [BsonElement("unit")]
    public string? Unit { get; set; }
    
    [BsonElement("property_id")]
    [BsonRepresentation(BsonType.ObjectId)]
    public string PropertyId { get; set; } = string.Empty;
}
```

EquipmentEntity.cs``` csharp
using MongoDB.Bson;
using MongoDB.Bson.Serialization.Attributes;

namespace Tems.Equipment.Infrastructure.Persistence.Entities;

public class EquipmentEntity
{
    [BsonId]
    [BsonRepresentation(BsonType.ObjectId)]
    public string Id { get; set; } = ObjectId.GenerateNewId().ToString();
    
    [BsonElement("serial_number")]
    public string SerialNumber { get; set; } = string.Empty;
    
    [BsonElement("asset_tag")]
    public string? AssetTag { get; set; }
    
    [BsonElement("status")]
    public string Status { get; set; } = "active";
    
    [BsonElement("definition")]
    public EmbeddedDefinition Definition { get; set; } = new();
    
    [BsonElement("purchase_info")]
    public PurchaseInfo? PurchaseInfo { get; set; }
    
    [BsonElement("location")]
    public LocationInfo? Location { get; set; }
    
    [BsonElement("assignment")]
    public AssignmentInfo? Assignment { get; set; }
    
    [BsonElement("parent_equipment_id")]
    [BsonRepresentation(BsonType.ObjectId)]
    public string? ParentEquipmentId { get; set; }
    
    [BsonElement("child_equipment_ids")]
    public List<string> ChildEquipmentIds { get; set; } = new();
    
    [BsonElement("notes")]
    public string? Notes { get; set; }
    
    [BsonElement("maintenance_history")]
    public List<MaintenanceRecord> MaintenanceHistory { get; set; } = new();
    
    [BsonElement("created_at")]
    public DateTime CreatedAt { get; set; }
    
    [BsonElement("updated_at")]
    public DateTime UpdatedAt { get; set; }
    
    [BsonElement("created_by")]
    public string CreatedBy { get; set; } = string.Empty;
    
    [BsonElement("is_archived")]
    public bool IsArchived { get; set; }
    
    [BsonElement("archived_at")]
    public DateTime? ArchivedAt { get; set; }
    
    [BsonElement("archived_by")]
    public string? ArchivedBy { get; set; }
}

public class EmbeddedDefinition
{
    [BsonElement("definition_id")]
    [BsonRepresentation(BsonType.ObjectId)]
    public string DefinitionId { get; set; } = string.Empty;
    
    [BsonElement("is_customized")]
    public bool IsCustomized { get; set; }
    
    [BsonElement("snapshot_at")]
    public DateTime SnapshotAt { get; set; }
    
    [BsonElement("name")]
    public string Name { get; set; } = string.Empty;
    
    [BsonElement("equipment_type_id")]
    [BsonRepresentation(BsonType.ObjectId)]
    public string EquipmentTypeId { get; set; } = string.Empty;
    
    [BsonElement("equipment_type_name")]
    public string EquipmentTypeName { get; set; } = string.Empty;
    
    [BsonElement("manufacturer")]
    public string? Manufacturer { get; set; }
    
    [BsonElement("model")]
    public string? Model { get; set; }
    
    [BsonElement("specifications")]
    public Dictionary<string, SpecificationValue> Specifications { get; set; } = new();
}

public class PurchaseInfo
{
    [BsonElement("purchase_date")]
    public DateTime? PurchaseDate { get; set; }
    
    [BsonElement("purchase_price")]
    public decimal? PurchasePrice { get; set; }
    
    [BsonElement("currency")]
    public string? Currency { get; set; }
    
    [BsonElement("vendor")]
    public string? Vendor { get; set; }
    
    [BsonElement("warranty_expiry")]
    public DateTime? WarrantyExpiry { get; set; }
}

public class LocationInfo
{
    [BsonElement("building")]
    public string? Building { get; set; }
    
    [BsonElement("room")]
    public string? Room { get; set; }
    
    [BsonElement("desk")]
    public string? Desk { get; set; }
}

public class AssignmentInfo
{
    [BsonElement("assigned_to_user_id")]
    [BsonRepresentation(BsonType.ObjectId)]
    public string? AssignedToUserId { get; set; }
    
    [BsonElement("assigned_to_name")]
    public string? AssignedToName { get; set; }
    
    [BsonElement("assigned_at")]
    public DateTime? AssignedAt { get; set; }
    
    [BsonElement("assignment_type")]
    public string? AssignmentType { get; set; }
}

public class MaintenanceRecord
{
    [BsonElement("date")]
    public DateTime Date { get; set; }
    
    [BsonElement("type")]
    public string Type { get; set; } = string.Empty;
    
    [BsonElement("description")]
    public string? Description { get; set; }
    
    [BsonElement("performed_by")]
    public string? PerformedBy { get; set; }
    
    [BsonElement("cost")]
    public decimal? Cost { get; set; }
}
```

 
Phase 3: Repository Layer
3.1 Create Repository Interfaces
Create under Tems.Equipment.Application/Interfaces/:
IPropertyRepository.cs``` csharp
using Tems.Equipment.Application.Models;

namespace Tems.Equipment.Application.Interfaces;

public interface IPropertyRepository
{
    Task<Property?> GetByIdAsync(string id, CancellationToken cancellationToken = default);
    Task<IEnumerable<Property>> GetAllAsync(CancellationToken cancellationToken = default);
    Task<Property?> GetByNameAsync(string name, CancellationToken cancellationToken = default);
    Task<IEnumerable<Property>> GetByCategoryAsync(string category, CancellationToken cancellationToken = default);
    Task<string> CreateAsync(Property property, CancellationToken cancellationToken = default);
    Task<bool> UpdateAsync(string id, Property property, CancellationToken cancellationToken = default);
    Task<bool> DeleteAsync(string id, CancellationToken cancellationToken = default);
    Task<bool> ExistsAsync(string name, CancellationToken cancellationToken = default);
}
```

Follow the same pattern for:
IEquipmentTypeRepository.cs
IEquipmentDefinitionRepository.cs
IEquipmentRepository.cs
3.2 Create Repository Implementations
Create under Tems.Equipment.Infrastructure/Persistence/Repositories/:
PropertyRepository.cs``` csharp
using MongoDB.Driver;
using Tems.Equipment.Application.Interfaces;
using Tems.Equipment.Application.Models;
using Tems.Equipment.Infrastructure.Persistence.Entities;

namespace Tems.Equipment.Infrastructure.Persistence.Repositories;

public class PropertyRepository : IPropertyRepository
{
    private readonly IMongoCollection<PropertyEntity> _collection;

    public PropertyRepository(IMongoDatabase database)
    {
        _collection = database.GetCollection<PropertyEntity>("properties");
        CreateIndexes();
    }

    private void CreateIndexes()
    {
        var indexKeys = Builders<PropertyEntity>.IndexKeys.Ascending(x => x.Name);
        var indexOptions = new CreateIndexOptions { Unique = true };
        var indexModel = new CreateIndexModel<PropertyEntity>(indexKeys, indexOptions);
        _collection.Indexes.CreateOneAsync(indexModel);

        _collection.Indexes.CreateOneAsync(
            new CreateIndexModel<PropertyEntity>(
                Builders<PropertyEntity>.IndexKeys.Ascending(x => x.Category)));
    }

    public async Task<Property?> GetByIdAsync(string id, CancellationToken cancellationToken = default)
    {
        var entity = await _collection.Find(x => x.Id == id)
            .FirstOrDefaultAsync(cancellationToken);
        return entity != null ? MapToModel(entity) : null;
    }

    public async Task<IEnumerable<Property>> GetAllAsync(CancellationToken cancellationToken = default)
    {
        var entities = await _collection.Find(_ => true)
            .ToListAsync(cancellationToken);
        return entities.Select(MapToModel);
    }

    public async Task<Property?> GetByNameAsync(string name, CancellationToken cancellationToken = default)
    {
        var entity = await _collection.Find(x => x.Name.ToLower() == name.ToLower())
            .FirstOrDefaultAsync(cancellationToken);
        return entity != null ? MapToModel(entity) : null;
    }

    public async Task<IEnumerable<Property>> GetByCategoryAsync(string category, CancellationToken cancellationToken = default)
    {
        var entities = await _collection.Find(x => x.Category == category)
            .ToListAsync(cancellationToken);
        return entities.Select(MapToModel);
    }

    public async Task<string> CreateAsync(Property property, CancellationToken cancellationToken = default)
    {
        var entity = MapToEntity(property);
        entity.CreatedAt = DateTime.UtcNow;
        entity.UpdatedAt = DateTime.UtcNow;
        await _collection.InsertOneAsync(entity, cancellationToken: cancellationToken);
        return entity.Id;
    }

    public async Task<bool> UpdateAsync(string id, Property property, CancellationToken cancellationToken = default)
    {
        var entity = MapToEntity(property);
        entity.Id = id;
        entity.UpdatedAt = DateTime.UtcNow;
        
        var result = await _collection.ReplaceOneAsync(
            x => x.Id == id,
            entity,
            cancellationToken: cancellationToken);
        
        return result.ModifiedCount > 0;
    }

    public async Task<bool> DeleteAsync(string id, CancellationToken cancellationToken = default)
    {
        var result = await _collection.DeleteOneAsync(x => x.Id == id, cancellationToken);
        return result.DeletedCount > 0;
    }

    public async Task<bool> ExistsAsync(string name, CancellationToken cancellationToken = default)
    {
        var count = await _collection.CountDocumentsAsync(
            x => x.Name.ToLower() == name.ToLower(),
            cancellationToken: cancellationToken);
        return count > 0;
    }

    private static Property MapToModel(PropertyEntity entity)
    {
        // Implement mapping logic
        return new Property
        {
            Id = entity.Id,
            Name = entity.Name,
            Description = entity.Description,
            DataType = entity.DataType,
            Category = entity.Category,
            // Map other properties
        };
    }

    private static PropertyEntity MapToEntity(Property model)
    {
        // Implement mapping logic
        return new PropertyEntity
        {
            Name = model.Name,
            Description = model.Description,
            DataType = model.DataType,
            Category = model.Category,
            // Map other properties
        };
    }
}
```

Follow similar pattern for other repositories. Key considerations:
EquipmentTypeRepository: Index on name (unique), is_archived, parent_type_id
EquipmentDefinitionRepository: Indexes on equipment_type_id, name (text), tags, compound {equipment_type_id: 1, is_archived: 1}
EquipmentRepository: Indexes on serial_number (unique), asset_tag (unique), definition.definition_id, definition.equipment_type_id, status, assignment.assigned_to_user_id, parent_equipment_id, wildcard index on definition.specifications.$**
 
Phase 4: Application Layer - DTOs and Commands/Queries
4.1 Create Domain Models
Create under Tems.Equipment.Application/Models/:
Property.cs, EquipmentType.cs, EquipmentDefinition.cs, Equipment.cs
4.2 Create Commands and Queries
Create under Tems.Equipment.Contract/Features/Properties/:
CreatePropertyCommand.cs``` csharp
using MediatR;

namespace Tems.Equipment.Contract.Features.Properties;

public record CreatePropertyCommand(
    string Name,
    string? Description,
    string DataType,
    string? Category,
    List<string>? EnumValues,
    string? Unit,
    string CreatedBy
) : IRequest<CreatePropertyResponse>;

public record CreatePropertyResponse(string Id);
```

UpdatePropertyCommand.cs, DeletePropertyCommand.cs, GetPropertyQuery.cs, GetAllPropertiesQuery.cs
4.3 Create Command Handlers
Create under Tems.Equipment.Application/Features/Properties/:
CreatePropertyHandler.cs``` csharp
using MediatR;
using Tems.Equipment.Application.Interfaces;
using Tems.Equipment.Application.Models;
using Tems.Equipment.Contract.Features.Properties;

namespace Tems.Equipment.Application.Features.Properties;

public class CreatePropertyHandler : IRequestHandler<CreatePropertyCommand, CreatePropertyResponse>
{
    private readonly IPropertyRepository _repository;

    public CreatePropertyHandler(IPropertyRepository repository)
    {
        _repository = repository;
    }

    public async Task<CreatePropertyResponse> Handle(CreatePropertyCommand request, CancellationToken cancellationToken)
    {
        // Validate property doesn't exist
        if (await _repository.ExistsAsync(request.Name, cancellationToken))
        {
            throw new InvalidOperationException($"Property with name '{request.Name}' already exists");
        }

        var property = new Property
        {
            Name = request.Name,
            Description = request.Description,
            DataType = request.DataType,
            Category = request.Category,
            EnumValues = request.EnumValues ?? new List<string>(),
            Unit = request.Unit,
            CreatedBy = request.CreatedBy
        };

        var id = await _repository.CreateAsync(property, cancellationToken);
        return new CreatePropertyResponse(id);
    }
}
```

Repeat for Update, Delete, Get, GetAll handlers.
4.4 Create Validators
Create under Tems.Equipment.Application/Features/Properties/Validators/:
CreatePropertyValidator.cs``` csharp
using FluentValidation;
using Tems.Equipment.Contract.Features.Properties;

namespace Tems.Equipment.Application.Features.Properties.Validators;

public class CreatePropertyValidator : AbstractValidator<CreatePropertyCommand>
{
    public CreatePropertyValidator()
    {
        RuleFor(x => x.Name)
            .NotEmpty()
            .MaximumLength(100);

        RuleFor(x => x.DataType)
            .NotEmpty()
            .Must(dt => new[] { "string", "number", "boolean", "date", "enum" }.Contains(dt))
            .WithMessage("DataType must be one of: string, number, boolean, date, enum");

        RuleFor(x => x.EnumValues)
            .NotEmpty()
            .When(x => x.DataType == "enum")
            .WithMessage("EnumValues must not be empty when DataType is enum");
    }
}
```

 
Phase 5: API Layer - FastEndpoints
5.1 Create Endpoints
Create under Tems.Equipment.API/Endpoints/Properties/:
CreatePropertyEndpoint.cs``` csharp
using FastEndpoints;
using MediatR;
using Tems.Equipment.Contract.Features.Properties;

namespace Tems.Equipment.API.Endpoints.Properties;

public class CreatePropertyEndpoint : Endpoint<CreatePropertyCommand, CreatePropertyResponse>
{
    private readonly IMediator _mediator;

    public CreatePropertyEndpoint(IMediator mediator)
    {
        _mediator = mediator;
    }

    public override void Configure()
    {
        Post("/api/equipment/properties");
        AllowAnonymous(); // Change based on auth requirements
    }

    public override async Task HandleAsync(CreatePropertyCommand req, CancellationToken ct)
    {
        var response = await _mediator.Send(req, ct);
        await SendCreatedAtAsync<GetPropertyEndpoint>(new { id = response.Id }, response, cancellation: ct);
    }
}
```

UpdatePropertyEndpoint.cs``` csharp
using FastEndpoints;
using MediatR;
using Tems.Equipment.Contract.Features.Properties;

namespace Tems.Equipment.API.Endpoints.Properties;

public class UpdatePropertyEndpoint : Endpoint<UpdatePropertyCommand>
{
    private readonly IMediator _mediator;

    public UpdatePropertyEndpoint(IMediator mediator)
    {
        _mediator = mediator;
    }

    public override void Configure()
    {
        Put("/api/equipment/properties/{id}");
        AllowAnonymous();
    }

    public override async Task HandleAsync(UpdatePropertyCommand req, CancellationToken ct)
    {
        var success = await _mediator.Send(req, ct);
        if (success)
            await SendNoContentAsync(ct);
        else
            await SendNotFoundAsync(ct);
    }
}
```

DeletePropertyEndpoint.cs, GetPropertyEndpoint.cs, GetAllPropertiesEndpoint.cs
Repeat the same structure for:
EquipmentTypes/ endpoints
EquipmentDefinitions/ endpoints
Equipments/ endpoints
 
Phase 6: Module Registration
6.1 Create Module Extension
Create Tems.Equipment.API/EquipmentApiModuleExtensions.cs:``` csharp
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Tems.Common.Database;
using Tems.Equipment.Application.Interfaces;
using Tems.Equipment.Infrastructure.Persistence.Repositories;

namespace Tems.Equipment.API;

public static class EquipmentApiModuleExtensions
{
    public static IServiceCollection AddEquipmentApiModule(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        // Register MongoDB (reuse common configuration)
        services.AddMongoDb(configuration);

        // Register repositories
        services.AddScoped<IPropertyRepository, PropertyRepository>();
        services.AddScoped<IEquipmentTypeRepository, EquipmentTypeRepository>();
        services.AddScoped<IEquipmentDefinitionRepository, EquipmentDefinitionRepository>();
        services.AddScoped<IEquipmentRepository, EquipmentRepository>();

        // Register MediatR handlers
        services.AddMediatR(cfg => 
            cfg.RegisterServicesFromAssembly(typeof(Tems.Equipment.Application.AssemblyMarker).Assembly));

        return services;
    }
}
```

6.2 Update Program.cs
Add module registration in Tems.Host/Program.cs:``` csharp
// Add modules
builder.Services.AddExampleApiModule(builder.Configuration);
builder.Services.AddEquipmentApiModule(builder.Configuration);
```

 
Phase 7: Special Considerations
7.1 Equipment Definition Usage Counter
When creating equipment, increment usage_count in definition:``` csharp
// In EquipmentRepository.CreateAsync
var filter = Builders<EquipmentDefinitionEntity>.Filter.Eq(x => x.Id, definitionId);
var update = Builders<EquipmentDefinitionEntity>.Update.Inc(x => x.UsageCount, 1);
await _definitionCollection.UpdateOneAsync(filter, update, cancellationToken: cancellationToken);
```

7.2 Definition Snapshot Logic
When creating equipment from definition:``` csharp
var definition = await _definitionRepository.GetByIdAsync(request.DefinitionId, cancellationToken);
var embeddedDefinition = new EmbeddedDefinition
{
    DefinitionId = definition.Id,
    IsCustomized = false,
    SnapshotAt = DateTime.UtcNow,
    Name = definition.Name,
    EquipmentTypeId = definition.EquipmentTypeId,
    EquipmentTypeName = definition.EquipmentTypeName,
    Manufacturer = definition.Manufacturer,
    Model = definition.Model,
    Specifications = new Dictionary<string, SpecificationValue>(definition.Specifications)
};
```

7.3 Customization Handling
If user modifies specifications after creation, set IsCustomized = true:``` csharp
equipment.Definition.IsCustomized = true;
equipment.Definition.Specifications[propertyName] = newValue;
```

7.4 Hierarchical Equipment
When creating child equipment, update parent's child_equipment_ids:``` csharp
var filter = Builders<EquipmentEntity>.Filter.Eq(x => x.Id, parentId);
var update = Builders<EquipmentEntity>.Update.Push(x => x.ChildEquipmentIds, childId);
await _collection.UpdateOneAsync(filter, update, cancellationToken: cancellationToken);
```

 
Phase 8: Testing Strategy
8.1 Unit Tests
Test each handler independently with mocked repositories
Test validation logic
Test mapping logic
8.2 Integration Tests
Test MongoDB operations with testcontainers
Test index creation
Test query performance with sample data
8.3 API Tests
Test all CRUD endpoints
Test validation errors
Test concurrent operations
 
Implementation Checklist
Create module structure (Phase 1)
Implement MongoDB entities (Phase 2)
Create repository interfaces (Phase 3.1)
Implement repositories with indexes (Phase 3.2)
Create domain models (Phase 4.1)
Create commands/queries (Phase 4.2)
Implement handlers (Phase 4.3)
Create validators (Phase 4.4)
Create FastEndpoints (Phase 5)
Register module (Phase 6)
Implement special logic (Phase 7)
Add unit tests
Add integration tests
Test end-to-end flow
Performance test with 100k+ documents
Document API with Swagger annotations
 
</details>

