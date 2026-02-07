---
name: database-skill
description: Design and manage databases by creating tables, migrations, and well-structured schemas. Use for backend systems.
---

# Database Design Skill

## Instructions

1. **Schema Design**
   - Identify entities and relationships
   - Normalize data appropriately
   - Define primary and foreign keys
   - Choose correct data types

2. **Table Creation**
   - Create tables with clear naming conventions
   - Apply constraints (NOT NULL, UNIQUE)
   - Add indexes for performance
   - Include timestamps where needed

3. **Migrations**
   - Create versioned migration files
   - Apply schema changes incrementally
   - Support rollback for failed migrations
   - Keep migrations consistent across environments

## Best Practices
- Design schema before implementation
- Keep tables focused and minimal
- Avoid breaking changes in migrations
- Index frequently queried columns
- Backup data before destructive operations

## Example Structure

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
