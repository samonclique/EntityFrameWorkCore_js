# EntityCoreFrameWork_js
A comprehensive guide on learning entity core framework in Javascript
# EntityCore Framework

A lightweight, powerful entity management framework for modern applications that provides intuitive data modeling, relationship management, and query capabilities.

## Table of Contents

- [Installation](#installation)
- [Quick Start](#quick-start)
- [Core Concepts](#core-concepts)
- [Entity Definition](#entity-definition)
- [Relationships](#relationships)
- [Query Builder](#query-builder)
- [Validation](#validation)
- [Middleware](#middleware)
- [Configuration](#configuration)
- [Advanced Features](#advanced-features)
- [API Reference](#api-reference)
- [Examples](#examples)
- [Contributing](#contributing)
- [License](#license)

## Installation

### NPM
```bash
npm install entitycore
```

### Yarn
```bash
yarn add entitycore
```

### CDN
```html
<script src="https://unpkg.com/entitycore@latest/dist/entitycore.min.js"></script>
```

## Quick Start

```javascript
import { EntityCore, Entity, Field } from 'entitycore';

// Initialize EntityCore
const core = new EntityCore({
  database: 'sqlite://./data.db',
  logging: true
});

// Define an entity
@Entity('users')
class User {
  @Field({ type: 'string', primary: true })
  id;

  @Field({ type: 'string', required: true })
  name;

  @Field({ type: 'string', unique: true })
  email;

  @Field({ type: 'datetime', default: () => new Date() })
  createdAt;
}

// Register entity
core.register(User);

// Use the entity
async function example() {
  await core.initialize();
  
  const user = await User.create({
    id: '1',
    name: 'John Doe',
    email: 'john@example.com'
  });
  
  console.log('Created user:', user);
}
```

## Core Concepts

### Entities
Entities represent data models in your application. They define the structure, validation rules, and relationships of your data.

### Fields
Fields define the properties of an entity, including data types, constraints, and validation rules.

### Repository Pattern
EntityCore uses the repository pattern to provide a consistent interface for data operations across different storage backends.

### Query Builder
A fluent, chainable API for building complex queries with type safety and IDE support.

## Entity Definition

### Basic Entity

```javascript
@Entity('products')
class Product {
  @Field({ type: 'uuid', primary: true, generated: true })
  id;

  @Field({ type: 'string', required: true, maxLength: 100 })
  name;

  @Field({ type: 'text' })
  description;

  @Field({ type: 'decimal', precision: 10, scale: 2 })
  price;

  @Field({ type: 'integer', default: 0 })
  stock;

  @Field({ type: 'boolean', default: true })
  isActive;

  @Field({ type: 'json' })
  metadata;
}
```

### Field Types

| Type | Description | Options |
|------|-------------|---------|
| `string` | Variable length text | `maxLength`, `minLength` |
| `text` | Long text content | None |
| `integer` | Whole numbers | `min`, `max` |
| `decimal` | Decimal numbers | `precision`, `scale` |
| `boolean` | True/false values | None |
| `datetime` | Date and time | `format` |
| `date` | Date only | `format` |
| `uuid` | UUID strings | `version` |
| `json` | JSON objects | `schema` |
| `enum` | Enumerated values | `values` |

### Field Options

```javascript
@Field({
  type: 'string',
  required: true,        // Field is mandatory
  unique: true,          // Must be unique
  default: 'N/A',        // Default value
  nullable: false,       // Can be null
  primary: false,        // Primary key
  generated: false,      // Auto-generated
  index: true,          // Create database index
  transform: (val) => val.toLowerCase(), // Transform on set
  validate: (val) => val.length > 0      // Custom validation
})
name;
```

## Relationships

### One-to-Many

```javascript
@Entity('authors')
class Author {
  @Field({ type: 'uuid', primary: true, generated: true })
  id;

  @Field({ type: 'string', required: true })
  name;

  @HasMany(() => Book, 'authorId')
  books;
}

@Entity('books')
class Book {
  @Field({ type: 'uuid', primary: true, generated: true })
  id;

  @Field({ type: 'string', required: true })
  title;

  @Field({ type: 'uuid' })
  authorId;

  @BelongsTo(() => Author, 'authorId')
  author;
}
```

### Many-to-Many

```javascript
@Entity('users')
class User {
  @Field({ type: 'uuid', primary: true, generated: true })
  id;

  @Field({ type: 'string', required: true })
  username;

  @ManyToMany(() => Role, 'user_roles', 'userId', 'roleId')
  roles;
}

@Entity('roles')
class Role {
  @Field({ type: 'uuid', primary: true, generated: true })
  id;

  @Field({ type: 'string', required: true })
  name;

  @ManyToMany(() => User, 'user_roles', 'roleId', 'userId')
  users;
}
```

### One-to-One

```javascript
@Entity('users')
class User {
  @Field({ type: 'uuid', primary: true, generated: true })
  id;

  @Field({ type: 'string', required: true })
  email;

  @HasOne(() => Profile, 'userId')
  profile;
}

@Entity('profiles')
class Profile {
  @Field({ type: 'uuid', primary: true, generated: true })
  id;

  @Field({ type: 'string' })
  firstName;

  @Field({ type: 'string' })
  lastName;

  @Field({ type: 'uuid' })
  userId;

  @BelongsTo(() => User, 'userId')
  user;
}
```

## Query Builder

### Basic Queries

```javascript
// Find all
const users = await User.findAll();

// Find by primary key
const user = await User.findByPk('user-id-123');

// Find one with conditions
const user = await User.findOne({
  where: { email: 'john@example.com' }
});

// Find with multiple conditions
const activeUsers = await User.findAll({
  where: {
    isActive: true,
    createdAt: { $gte: new Date('2023-01-01') }
  }
});
```

### Advanced Queries

```javascript
// Complex where conditions
const users = await User.findAll({
  where: {
    $or: [
      { name: { $like: '%John%' } },
      { email: { $like: '%john%' } }
    ],
    isActive: true,
    createdAt: {
      $between: [new Date('2023-01-01'), new Date('2023-12-31')]
    }
  },
  order: [['createdAt', 'DESC']],
  limit: 10,
  offset: 20
});

// Aggregations
const stats = await User.aggregate({
  $group: {
    _id: '$department',
    count: { $sum: 1 },
    avgSalary: { $avg: '$salary' }
  }
});
```

### Query Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `$eq` | Equal | `{ age: { $eq: 25 } }` |
| `$ne` | Not equal | `{ status: { $ne: 'inactive' } }` |
| `$gt` | Greater than | `{ price: { $gt: 100 } }` |
| `$gte` | Greater than or equal | `{ score: { $gte: 80 } }` |
| `$lt` | Less than | `{ age: { $lt: 65 } }` |
| `$lte` | Less than or equal | `{ discount: { $lte: 0.5 } }` |
| `$in` | In array | `{ category: { $in: ['A', 'B'] } }` |
| `$nin` | Not in array | `{ tag: { $nin: ['deprecated'] } }` |
| `$like` | Pattern match | `{ name: { $like: '%john%' } }` |
| `$between` | Between values | `{ date: { $between: [start, end] } }` |

### Relationships in Queries

```javascript
// Include related data
const users = await User.findAll({
  include: ['profile', 'roles']
});

// Nested includes
const authors = await Author.findAll({
  include: {
    books: {
      include: ['publisher']
    }
  }
});

// Filter by related data
const activeAuthors = await Author.findAll({
  include: 'books',
  where: {
    '$books.isPublished$': true
  }
});
```

## Validation

### Built-in Validators

```javascript
@Entity('users')
class User {
  @Field({
    type: 'string',
    validate: {
      isEmail: true,        // Email format
      notEmpty: true,       // Not empty
      len: [5, 50],        // Length between 5-50
      isAlphanumeric: true  // Only letters and numbers
    }
  })
  email;

  @Field({
    type: 'integer',
    validate: {
      min: 18,             // Minimum value
      max: 100,            // Maximum value
      isInt: true          // Integer validation
    }
  })
  age;
}
```

### Custom Validators

```javascript
@Field({
  type: 'string',
  validate: {
    isStrongPassword(value) {
      if (!/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$/.test(value)) {
        throw new Error('Password must be at least 8 characters with uppercase, lowercase, number, and special character');
      }
    }
  }
})
password;
```

### Entity-Level Validation

```javascript
@Entity('orders')
class Order {
  @Field({ type: 'decimal' })
  subtotal;

  @Field({ type: 'decimal' })
  tax;

  @Field({ type: 'decimal' })
  total;

  // Entity-level validation
  @Validate
  validateTotal() {
    if (this.total !== this.subtotal + this.tax) {
      throw new Error('Total must equal subtotal plus tax');
    }
  }
}
```

## Middleware

### Hooks

```javascript
@Entity('users')
class User {
  @Field({ type: 'string' })
  email;

  @Field({ type: 'string' })
  password;

  // Before create hook
  @BeforeCreate
  static async hashPassword(user) {
    if (user.password) {
      user.password = await bcrypt.hash(user.password, 10);
    }
  }

  // After find hook
  @AfterFind
  static hidePassword(users) {
    const userArray = Array.isArray(users) ? users : [users];
    userArray.forEach(user => {
      if (user) delete user.password;
    });
  }
}
```

### Available Hooks

- `@BeforeValidate` - Before validation
- `@AfterValidate` - After validation
- `@BeforeCreate` - Before creating
- `@AfterCreate` - After creating
- `@BeforeUpdate` - Before updating
- `@AfterUpdate` - After updating
- `@BeforeDestroy` - Before deleting
- `@AfterDestroy` - After deleting
- `@BeforeFind` - Before finding
- `@AfterFind` - After finding

## Configuration

### Database Configuration

```javascript
const core = new EntityCore({
  // Database connection
  database: {
    type: 'postgresql',
    host: 'localhost',
    port: 5432,
    database: 'myapp',
    username: 'user',
    password: 'password',
    ssl: false
  },

  // Connection pool
  pool: {
    max: 10,
    min: 2,
    idle: 30000,
    acquire: 60000
  },

  // Logging
  logging: process.env.NODE_ENV === 'development',
  
  // Migrations
  migrations: {
    directory: './migrations',
    autoRun: true
  },

  // Cache
  cache: {
    enabled: true,
    ttl: 300,
    max: 1000
  }
});
```

### Environment Variables

```bash
# Database
DB_TYPE=postgresql
DB_HOST=localhost
DB_PORT=5432
DB_NAME=myapp
DB_USER=username
DB_PASSWORD=password

# EntityCore
ENTITYCORE_LOGGING=true
ENTITYCORE_CACHE_ENABLED=true
ENTITYCORE_CACHE_TTL=300
```

## Advanced Features

### Transactions

```javascript
await core.transaction(async (trx) => {
  const user = await User.create({
    name: 'John Doe',
    email: 'john@example.com'
  }, { transaction: trx });

  await Profile.create({
    userId: user.id,
    firstName: 'John',
    lastName: 'Doe'
  }, { transaction: trx });

  // If any operation fails, entire transaction rolls back
});
```

### Migrations

```javascript
// migrations/001_create_users.js
export default {
  up: async (queryInterface) => {
    await queryInterface.createTable('users', {
      id: {
        type: 'UUID',
        primaryKey: true,
        defaultValue: 'gen_random_uuid()'
      },
      name: {
        type: 'STRING',
        allowNull: false
      },
      email: {
        type: 'STRING',
        unique: true,
        allowNull: false
      },
      createdAt: {
        type: 'DATE',
        defaultValue: 'NOW()'
      }
    });
  },

  down: async (queryInterface) => {
    await queryInterface.dropTable('users');
  }
};
```

### Plugins

```javascript
// Custom plugin
class AuditPlugin {
  install(entityCore) {
    entityCore.addHook('beforeCreate', this.addCreatedAt);
    entityCore.addHook('beforeUpdate', this.addUpdatedAt);
  }

  addCreatedAt(entity) {
    entity.createdAt = new Date();
  }

  addUpdatedAt(entity) {
    entity.updatedAt = new Date();
  }
}

// Use plugin
core.use(new AuditPlugin());
```

## API Reference

### EntityCore Class

#### Methods

- `register(EntityClass)` - Register an entity
- `initialize()` - Initialize the framework
- `transaction(callback)` - Execute in transaction
- `close()` - Close database connections

### Entity Methods

#### Static Methods

- `create(data, options)` - Create new instance
- `findAll(options)` - Find multiple records
- `findOne(options)` - Find single record
- `findByPk(id, options)` - Find by primary key
- `update(data, options)` - Update records
- `destroy(options)` - Delete records
- `count(options)` - Count records
- `aggregate(pipeline)` - Aggregation queries

#### Instance Methods

- `save(options)` - Save instance
- `update(data, options)` - Update instance
- `destroy(options)` - Delete instance
- `reload(options)` - Reload from database

## Examples

### E-commerce Application

```javascript
@Entity('categories')
class Category {
  @Field({ type: 'uuid', primary: true, generated: true })
  id;

  @Field({ type: 'string', required: true })
  name;

  @Field({ type: 'string', unique: true })
  slug;

  @HasMany(() => Product, 'categoryId')
  products;
}

@Entity('products')
class Product {
  @Field({ type: 'uuid', primary: true, generated: true })
  id;

  @Field({ type: 'string', required: true })
  name;

  @Field({ type: 'decimal', precision: 10, scale: 2 })
  price;

  @Field({ type: 'uuid' })
  categoryId;

  @BelongsTo(() => Category, 'categoryId')
  category;

  @ManyToMany(() => Tag, 'product_tags', 'productId', 'tagId')
  tags;
}

@Entity('tags')
class Tag {
  @Field({ type: 'uuid', primary: true, generated: true })
  id;

  @Field({ type: 'string', required: true, unique: true })
  name;

  @ManyToMany(() => Product, 'product_tags', 'tagId', 'productId')
  products;
}

// Usage
const products = await Product.findAll({
  include: ['category', 'tags'],
  where: {
    price: { $between: [10, 100] },
    '$category.name$': 'Electronics'
  },
  order: [['createdAt', 'DESC']],
  limit: 20
});
```

### Blog System

```javascript
@Entity('posts')
class Post {
  @Field({ type: 'uuid', primary: true, generated: true })
  id;

  @Field({ type: 'string', required: true })
  title;

  @Field({ type: 'string', unique: true })
  slug;

  @Field({ type: 'text', required: true })
  content;

  @Field({ type: 'enum', values: ['draft', 'published', 'archived'] })
  status;

  @Field({ type: 'uuid' })
  authorId;

  @BelongsTo(() => User, 'authorId')
  author;

  @HasMany(() => Comment, 'postId')
  comments;

  @BeforeCreate
  static generateSlug(post) {
    post.slug = post.title.toLowerCase()
      .replace(/[^a-z0-9]+/g, '-')
      .replace(/^-|-$/g, '');
  }
}

@Entity('comments')
class Comment {
  @Field({ type: 'uuid', primary: true, generated: true })
  id;

  @Field({ type: 'text', required: true })
  content;

  @Field({ type: 'uuid' })
  postId;

  @Field({ type: 'uuid' })
  authorId;

  @BelongsTo(() => Post, 'postId')
  post;

  @BelongsTo(() => User, 'authorId')
  author;
}
```

## Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

### Development Setup

```bash
git clone https://github.com/your-org/entitycore.git
cd entitycore
npm install
npm run build
npm test
```

### Running Tests

```bash
# Unit tests
npm run test

# Integration tests
npm run test:integration

# Coverage
npm run test:coverage
```

## License

MIT License. See [LICENSE](LICENSE) file for details.

---

**EntityCore** - Making data management simple and powerful.
