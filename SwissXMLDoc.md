# XMLDocument Complete Usage Guide

## Table of Contents
1. [XPath Cheatsheet](#xpath-cheatsheet)
2. [Getting Started](#getting-started)
3. [Basic Reading Operations](#basic-reading-operations)
4. [Object Reading Operations](#object-reading-operations)
5. [Array Operations](#array-operations)
6. [Update Operations](#update-operations)
7. [Array Update Operations](#array-update-operations)
8. [Utility Functions](#utility-functions)
9. [Advanced Patterns](#advanced-patterns)
10. [Error Handling](#error-handling)
11. [Best Practices](#best-practices)

## XPath Cheatsheet

### Basic Syntax

| Syntax | Description | Example | Result |
|--------|-------------|---------|--------|
| `/` | Root element | `/Library` | Root Library element |
| `//` | Any descendant | `//Book` | All Book elements anywhere |
| `.` | Current node | `./Title` | Title child of current node |
| `..` | Parent node | `../Author` | Author sibling via parent |
| `@` | Attribute | `@id` | id attribute value |
| `*` | Any element | `//*` | All elements |
| `text()` | Text content | `Title/text()` | Text inside Title element |

### Selecting Elements

| Pattern | Description | Example | Selects |
|---------|-------------|---------|---------|
| `element` | Direct child | `Book` | Direct Book children |
| `//element` | Any descendant | `//Title` | All Title elements |
| `/root/child` | Absolute path | `/Library/Books` | Books under root Library |
| `parent/child` | Relative path | `Books/Book` | Book children of Books |
| `element[1]` | First element | `Book[1]` | First Book element |
| `element[last()]` | Last element | `Book[last()]` | Last Book element |
| `element[n]` | Nth element | `Book[2]` | Second Book element |

### Predicates (Filters)

| Predicate | Description | Example | Selects |
|-----------|-------------|---------|---------|
| `[@attr]` | Has attribute | `Book[@id]` | Books with id attribute |
| `[@attr="value"]` | Attribute equals | `Book[@category="fiction"]` | Fiction books |
| `[@attr!="value"]` | Attribute not equals | `Book[@category!="fiction"]` | Non-fiction books |
| `[element]` | Has child element | `Book[Price]` | Books with Price element |
| `[element="value"]` | Child element equals | `Book[InStock="true"]` | In-stock books |
| `[position()]` | Position-based | `Book[position()>1]` | Books after first |
| `[contains()]` | Contains text | `Book[contains(@category,"fic")]` | Category contains "fic" |
| `[starts-with()]` | Starts with text | `Book[starts-with(@id,"B")]` | IDs starting with "B" |

### Attribute Selection

| Syntax | Description | Example | Gets |
|--------|-------------|---------|------|
| `@attribute` | Attribute value | `@id` | Value of id attribute |
| `element/@attr` | Element's attribute | `Book/@category` | Category of Book |
| `//@attr` | All attributes | `//@id` | All id attributes |
| `*/@attr` | Any element's attr | `*/@currency` | All currency attributes |

### Text Selection

| Syntax | Description | Example | Gets |
|--------|-------------|---------|------|
| `text()` | Direct text | `Title/text()` | Text content of Title |
| `//text()` | All text nodes | `//text()` | All text in document |
| `normalize-space()` | Trimmed text | `normalize-space(Title)` | Title text trimmed |

### Multiple Conditions

| Operator | Description | Example | Selects |
|----------|-------------|---------|---------|
| `and` | Both conditions | `Book[@id="1" and @category="fiction"]` | Book with both conditions |
| `or` | Either condition | `Book[@category="fiction" or @category="mystery"]` | Fiction or mystery books |
| `not()` | Negation | `Book[not(@category="fiction")]` | Non-fiction books |
| `\|` | Union (multiple paths) | `//Title \| //Author` | All Titles and Authors |

### Positional Functions

| Function | Description | Example | Result |
|----------|-------------|---------|--------|
| `position()` | Current position | `Book[position()=1]` | First Book |
| `last()` | Last position | `Book[position()=last()]` | Last Book |
| `count()` | Count elements | `count(//Book)` | Number of Books |

### String Functions

| Function | Description | Example | Usage |
|----------|-------------|---------|-------|
| `contains(str, substr)` | Contains substring | `Book[contains(Title,"Java")]` | Books with "Java" in title |
| `starts-with(str, prefix)` | Starts with prefix | `Book[starts-with(@id,"B")]` | IDs starting with "B" |
| `substring(str, start, len)` | Extract substring | `substring(@id, 2, 3)` | Characters 2-4 of id |
| `string-length(str)` | String length | `Book[string-length(@id)>2]` | IDs longer than 2 chars |
| `normalize-space(str)` | Trim whitespace | `normalize-space(Title)` | Trimmed title text |
| `translate(str, from, to)` | Replace characters | `translate(@id, "abc", "ABC")` | Uppercase transformation |

### Numeric Functions

| Function | Description | Example | Usage |
|----------|-------------|---------|-------|
| `number()` | Convert to number | `number(Price)` | Price as number |
| `sum()` | Sum values | `sum(//Price)` | Total of all prices |
| `floor()` | Round down | `floor(Price)` | Price rounded down |
| `ceiling()` | Round up | `ceiling(Price)` | Price rounded up |
| `round()` | Round nearest | `round(Price)` | Price rounded nearest |

### Common XPath Patterns for XMLDocument

#### Reading Patterns
```xpath
# Get single value
//Book[1]/Title/text()
//Library/@name
//Book[@id="123"]/Price/text()

# Get arrays
//Book/Title/text()
//Book/@id
//Employee/Name/text()

# Complex conditions
//Book[Price < 30]
//Book[InStock="true" and @category="fiction"]
//Book[contains(Title, "Programming")]
```

#### Update Patterns
```xpath
# Update attributes
//Book[@id="1"]/@category
//Library/@established

# Update text content
//Book[@id="1"]/Price/text()
//Book[@id="1"]/Title/text()
//Info/Address/text()

# Update with conditions
//Book[InStock="false"]/InStock/text()
//Book[@category="fiction"]/Price/text()
```

#### Conditional Patterns
```xpath
# Existence checks
//Book[@id="123"]
//Library/Books
//Employee[Role="Manager"]

# Counting
count(//Book)
count(//Book[@category="fiction"])
count(//Book[InStock="true"])

# Complex selections
//Book[position() mod 2 = 0]  # Even positioned books
//Book[position() <= 3]       # First 3 books
//Book[Price = min(//Book/Price)]  # Cheapest book
```

### Advanced XPath Examples

#### E-commerce Scenarios
```xpath
# Products
//Product[Price < 50 and InStock="true"]
//Product[Category="Electronics"]/Specifications/Feature
//Product[contains(Name, "iPhone") and Color="Black"]

# Orders
//Order[Status="Pending" and Total > 100]
//Order/Items/Item[Quantity > 1]
//Customer[Address/Country="USA"]/Orders/Order
```

#### Document Processing
```xpath
# Configuration files
//Setting[@name="database"]/Value
//Server[Environment="production"]/Port
//Config/Database[Type="PostgreSQL"]/ConnectionString

# Logs and reports
//LogEntry[Level="ERROR"]
//Report[Date > "2024-01-01"]/Summary
//Event[Severity="HIGH" and Source="Security"]
```

#### Data Transformation
```xpath
# Content management
//Article[PublishDate < "2024-01-01" and Status="Draft"]
//User[Role="Admin"]/Permissions/Permission
//Page[Template="blog" and Language="en"]

# API responses
//Response/Data/Items/Item[Active="true"]
//Result[Success="true"]/Payload
//Error[Code="404"]/Message
```

### XPath Testing Tips

1. **Start Simple**: Begin with basic paths and add complexity
   ```xpath
   //Book              # Start here
   //Book[@id]         # Add attribute filter
   //Book[@id="1"]     # Add specific value
   ```

2. **Use Browser DevTools**: Test XPath in browser console
   ```javascript
   $x('//Book[@category="fiction"]')  // Chrome/Firefox
   ```

3. **Test Incrementally**: Build complex expressions step by step
   ```xpath
   //Book                                    # All books
   //Book[@category="fiction"]              # Fiction books
   //Book[@category="fiction" and Price]    # With price
   //Book[@category="fiction" and Price < 30] # Under $30
   ```

4. **Validate with Count**: Use count() to verify selections
   ```xpath
   count(//Book)                    # Total books
   count(//Book[@category="fiction"]) # Fiction count
   ```

### Common XPath Mistakes

| Mistake | Wrong | Correct | Why |
|---------|-------|---------|-----|
| Missing text() | `//Title` | `//Title/text()` | Gets element vs text |
| Wrong quotes | `//Book[@id='1']` | `//Book[@id="1"]` | Use double quotes |
| Missing @ | `//Book[id="1"]` | `//Book[@id="1"]` | @ required for attributes |
| Wrong axis | `/Book` | `//Book` | Use // for any descendant |
| Position syntax | `//Book[0]` | `//Book[1]` | XPath is 1-indexed |

This cheatsheet covers the most commonly used XPath patterns for XML processing with the XMLDocument library.

## Getting Started

### Installation and Setup
```typescript
import { XMLDocument, XPathMapping, XMLObjectMapping } from './xml-utils';

// Sample XML for examples
const sampleXML = `
<Library>
  <Info name="City Library" established="1920">
    <Address>123 Main St</Address>
    <Phone>555-0123</Phone>
  </Info>
  <Books>
    <Book id="1" category="fiction">
      <Title>The Great Novel</Title>
      <Author>Jane Author</Author>
      <Price currency="USD">25.99</Price>
      <InStock>true</InStock>
    </Book>
    <Book id="2" category="science">
      <Title>Physics Today</Title>
      <Author>Dr. Science</Author>
      <Price currency="EUR">35.50</Price>
      <InStock>false</InStock>
    </Book>
  </Books>
  <Staff>
    <Employee id="101">
      <Name>John Librarian</Name>
      <Role>Head Librarian</Role>
    </Employee>
  </Staff>
</Library>
`;

// Create XMLDocument instance (parse once)
const xmlDoc = new XMLDocument(sampleXML);
```

## Basic Reading Operations

### 1. `getText(xpath, options?)`

**Purpose:** Get a single text value using XPath

**Enhanced Features:**
- **Fallback Support**: Automatically handles string expressions like `count()`, `concat()`
- **Explicit Node Types**: Uses `XPathResult.FIRST_ORDERED_NODE_TYPE` for better performance
- **Smart Value Extraction**: Handles attributes, text nodes, and element content

**Parameters:**
- `xpath`: XPath expression
- `options`: Optional settings (`{ trim?: boolean }`)

**Examples:**
```typescript
// Get library name (attribute)
const libraryName = xmlDoc.getText('//Info/@name');
// Result: "City Library"

// Get library address (element text)
const address = xmlDoc.getText('//Address/text()');
// Result: "123 Main St"

// Get first book title
const firstBookTitle = xmlDoc.getText('//Book[1]/Title/text()');
// Result: "The Great Novel"

// Get book title by ID
const bookTitle = xmlDoc.getText('//Book[@id="2"]/Title/text()');
// Result: "Physics Today"

// String expressions (automatic fallback)
const bookCount = xmlDoc.getText('count(//Book)');
// Result: "2"

// Concatenation
const summary = xmlDoc.getText('concat("Library: ", //Info/@name)');
// Result: "Library: City Library"

// With options
const phone = xmlDoc.getText('//Phone/text()', { trim: true });
// Result: "555-0123" (trimmed)
```

### 2. `getTextArray(xpath, options?)`

**Purpose:** Get multiple text values as an array

**Parameters:**
- `xpath`: XPath expression that matches multiple nodes
- `options`: Optional settings

**Examples:**
```typescript
// Get all book titles
const allTitles = xmlDoc.getTextArray('//Book/Title/text()');
// Result: ["The Great Novel", "Physics Today"]

// Get all book IDs
const bookIds = xmlDoc.getTextArray('//Book/@id');
// Result: ["1", "2"]

// Get all authors
const authors = xmlDoc.getTextArray('//Author/text()');
// Result: ["Jane Author", "Dr. Science"]

// Get books in specific category
const fictionTitles = xmlDoc.getTextArray('//Book[@category="fiction"]/Title/text()');
// Result: ["The Great Novel"]

// Get all prices with currency
const prices = xmlDoc.getTextArray('//Price/text()');
// Result: ["25.99", "35.50"]
```

### 3. `getElements(xpath)`

**Purpose:** Get DOM elements matching XPath

**Parameters:**
- `xpath`: XPath expression

**Examples:**
```typescript
// Get all Book elements
const bookElements = xmlDoc.getElements('//Book');
// Result: Array of Element objects

// Get Info element
const infoElements = xmlDoc.getElements('//Info');
// Result: [Element] - Info element

// Get books by category
const fictionBooks = xmlDoc.getElements('//Book[@category="fiction"]');
// Result: Array of fiction Book elements

// Get elements with conditions
const expensiveBooks = xmlDoc.getElements('//Book[Price > 30]');
// Result: Books with price > 30
```

### 4. `getElementsAsXML(xpath)`

**Purpose:** Get elements as XML strings

**Parameters:**
- `xpath`: XPath expression

**Examples:**
```typescript
// Get all books as XML strings
const bookXMLs = xmlDoc.getElementsAsXML('//Book');
// Result: Array of XML strings for each book

// Get employee info as XML
const employeeXML = xmlDoc.getElementsAsXML('//Employee');
// Result: ["<Employee id=\"101\"><Name>John Librarian</Name>..."]

// Get specific book as XML
const firstBookXML = xmlDoc.getElementsAsXML('//Book[1]');
// Result: Complete XML for first book
```

## Object Reading Operations

### 5. `readObject(mapping, options?)`

**Purpose:** Read a single object using XPath mapping

**Enhanced Features:**
- **String Expression Support**: Handles `count()`, calculations, etc.
- **Robust Value Extraction**: Improved fallback for complex XPath expressions
- **Better Error Handling**: More detailed error messages

**Parameters:**
- `mapping`: Object with key-XPath pairs
- `options`: Optional settings

**Examples:**
```typescript
// Read library info
const libraryInfo = xmlDoc.readObject({
  name: '//Info/@name',
  established: '//Info/@established',
  address: '//Address/text()',
  phone: '//Phone/text()',
  bookCount: 'count(//Book)',
  totalValue: 'sum(//Price)'
});
// Result: { name: "City Library", established: "1920", address: "123 Main St",
//          phone: "555-0123", bookCount: "2", totalValue: "61.49" }

// Read first book details
const firstBook = xmlDoc.readObject({
  id: '//Book[1]/@id',
  title: '//Book[1]/Title/text()',
  author: '//Book[1]/Author/text()',
  price: '//Book[1]/Price/text()',
  currency: '//Book[1]/Price/@currency',
  inStock: '//Book[1]/InStock/text()'
});

// Read specific book by ID
const specificBook = xmlDoc.readObject({
  title: '//Book[@id="2"]/Title/text()',
  category: '//Book[@id="2"]/@category',
  inStock: '//Book[@id="2"]/InStock/text()',
  available: '//Book[@id="2"][InStock="true"]'  // Returns element or empty
});
```

### 6. `readObjectArray(containerXPath, itemMapping, options?)`

**Purpose:** Read an array of objects

**Enhanced Features:**
- **Improved Context Handling**: Better relative XPath resolution
- **String Expression Support**: Works with calculations within item context
- **Explicit Result Types**: Uses proper XPath result types for performance

**Parameters:**
- `containerXPath`: XPath to individual items
- `itemMapping`: Mapping for each item (relative XPaths)
- `options`: Optional settings

**Examples:**
```typescript
// Read all books
const allBooks = xmlDoc.readObjectArray('//Book', {
  id: '@id',
  category: '@category',
  title: 'Title/text()',
  author: 'Author/text()',
  price: 'Price/text()',
  currency: 'Price/@currency',
  inStock: 'InStock/text()',
  // String expressions work in item context
  priceWithCurrency: 'concat(Price/text(), " ", Price/@currency)'
});

// Read only fiction books
const fictionBooks = xmlDoc.readObjectArray('//Book[@category="fiction"]', {
  id: '@id',
  title: 'Title/text()',
  author: 'Author/text()',
  discountPrice: 'Price/text() * 0.9'  // Calculation
});

// Read staff members
const staff = xmlDoc.readObjectArray('//Employee', {
  id: '@id',
  name: 'Name/text()',
  role: 'Role/text()',
  isManager: 'contains(Role/text(), "Manager")'  // Boolean expression
});
```

### 7. `readWithMapping(mapping)`

**Purpose:** Advanced reading with complex type definitions

**Enhanced Features:**
- **Better Type Handling**: Improved support for different data types
- **Robust Array Processing**: Enhanced array object handling
- **Error Recovery**: Better fallback behavior

**Parameters:**
- `mapping`: Complex mapping object with type specifications

**Examples:**
```typescript
// Advanced mapping with different data types
const complexMapping: XMLObjectMapping = {
  libraryName: {
    xpath: '//Info/@name',
    type: 'attribute'
  },
  establishedYear: {
    xpath: 'number(//Info/@established)',
    type: 'text'  // Handles number conversion
  },
  address: {
    xpath: '//Address/text()',
    type: 'text'
  },
  bookTitles: {
    xpath: '//Book/Title/text()',
    type: 'array'
  },
  books: {
    xpath: '//Books',
    type: 'array',
    arrayItemXPath: '//Book',
    arrayItemMapping: {
      id: '@id',
      title: 'Title/text()',
      price: 'number(Price/text())',  // Numeric conversion
      available: 'InStock/text() = "true"'  // Boolean expression
    }
  },
  bookElements: {
    xpath: '//Book',
    type: 'element'
  },
  statistics: {
    xpath: 'concat("Books: ", count(//Book), ", Staff: ", count(//Employee))',
    type: 'text'
  }
};

const complexData = xmlDoc.readWithMapping(complexMapping);
```

## Update Operations

### 8. `updateByXPath(updates)`

**Purpose:** Update multiple properties using XPath mappings

**Enhanced Features:**
- **Explicit Node Types**: Uses `XPathResult.FIRST_ORDERED_NODE_TYPE` for reliability
- **Method Chaining**: Returns `this` for fluent API
- **Better Error Handling**: More specific error messages

**Parameters:**
- `updates`: Object with XPath-value pairs

**Examples:**
```typescript
// Update library info (chaining)
xmlDoc
  .updateByXPath({
    '//Info/@name': 'Central Library',
    '//Address/text()': '456 New Street',
    '//Phone/text()': '555-9999'
  })
  .updateByXPath({
    '//Info/@established': '1925'
  });

// Update specific book price
xmlDoc.updateByXPath({
  '//Book[@id="1"]/Price/text()': '29.99',
  '//Book[@id="1"]/InStock/text()': 'false',
  '//Book[@id="1"]/Price/@currency': 'EUR'
});

// Update multiple books
xmlDoc.updateByXPath({
  '//Book[@id="1"]/Price/text()': '22.99',
  '//Book[@id="2"]/Price/text()': '39.99',
  '//Book[@category="fiction"]/InStock/text()': 'true'
});
```

## Array Update Operations

### 9. `updateObjectArray(containerXPath, objects, itemMapping, itemElementName)`

**Purpose:** Replace entire array with new objects

**Enhanced Features:**
- **Smart Attribute Handling**: Supports nested attributes like `Price/@currency`
- **Flexible Element Creation**: Handles both simple and complex element structures
- **Better Path Resolution**: Improved handling of element and attribute paths

**Parameters:**
- `containerXPath`: XPath to container element
- `objects`: Array of new objects
- `itemMapping`: Property mapping for objects
- `itemElementName`: Element name for each item

**Examples:**
```typescript
// Replace all books
const newBooks = [
  {
    id: '1',
    category: 'mystery',
    title: 'Mystery Novel',
    author: 'Mystery Writer',
    price: '24.99',
    currency: 'USD',
    inStock: 'true'
  },
  {
    id: '2',
    category: 'biography',
    title: 'Life Story',
    author: 'Bio Writer',
    price: '32.50',
    currency: 'EUR',
    inStock: 'true'
  }
];

const bookMapping = {
  id: '@id',
  category: '@category',
  title: 'Title',
  author: 'Author',
  price: 'Price',
  currency: 'Price/@currency',  // Nested attribute
  inStock: 'InStock'
};

xmlDoc.updateObjectArray('//Books', newBooks, bookMapping, 'Book');
```

### 10. `updateObjectArrayItems(itemXPath, updates, conditionXPath?, conditionValue?)`

**Purpose:** Update specific items in array

**Enhanced Features:**
- **Nested Path Support**: Handles deep element paths like `Price/Amount/text()`
- **Auto Element Creation**: Creates missing elements when updating
- **Complex Attribute Updates**: Supports attributes on nested elements

**Parameters:**
- `itemXPath`: XPath to items
- `updates`: Properties to update
- `conditionXPath`: Optional condition XPath
- `conditionValue`: Optional condition value

**Examples:**
```typescript
// Update specific book by ID
xmlDoc.updateObjectArrayItems(
  '//Book',
  {
    'Price/text()': '19.99',
    'InStock/text()': 'false',
    'Price/@currency': 'USD'
  },
  '@id',
  '1'
);

// Update all fiction books
xmlDoc.updateObjectArrayItems(
  '//Book[@category="fiction"]',
  {
    'Price/text()': '15.99',
    'InStock/text()': 'true',
    'Discount/@percentage': '10'  // Creates Discount element with attribute
  }
);

// Update books with complex conditions
xmlDoc.updateObjectArrayItems(
  '//Book[Price > 30]',  // Books over $30
  {
    'Price/text()': '29.99',
    'Sale/Active/text()': 'true'  // Creates nested Sale/Active element
  }
);
```

### 11. `addObjectArrayItems(containerXPath, objects, itemMapping, itemElementName, dedupeKey?)`

**Purpose:** Add new items to existing array

**Enhanced Features:**
- **Deduplication Support**: Optional deduplication by key (default: "id")
- **Update Existing Items**: Updates existing items instead of creating duplicates
- **Complex Element Handling**: Supports nested elements and attributes
- **Smart Element Creation**: Creates missing child elements as needed

**Parameters:**
- `containerXPath`: XPath to container element
- `objects`: Array of new objects
- `itemMapping`: Property mapping for objects
- `itemElementName`: Element name for each item
- `dedupeKey`: Optional key for uniqueness checking (default: "id")

**Examples:**
```typescript
// Add new books (with deduplication by default 'id' key)
const newBooksToAdd = [
  {
    id: '3',
    category: 'history',
    title: 'World History',
    author: 'Historian',
    price: '45.00',
    currency: 'USD',
    inStock: 'true'
  },
  {
    id: '1',  // This will update existing book with id="1"
    category: 'mystery',
    title: 'Updated Mystery',
    author: 'New Author',
    price: '35.00',
    currency: 'USD',
    inStock: 'true'
  }
];

xmlDoc.addObjectArrayItems('//Books', newBooksToAdd, bookMapping, 'Book');

// Add new staff with custom deduplication key
const newStaff = [
  {
    employeeId: '102',
    name: 'Sarah Assistant',
    role: 'Assistant Librarian',
    department: 'Reference'
  }
];

xmlDoc.addObjectArrayItems(
  '//Staff',
  newStaff,
  {
    employeeId: '@id',
    name: 'Name',
    role: 'Role',
    department: 'Department'
  },
  'Employee',
  'employeeId'  // Custom deduplication key
);

// Add complex nested structures
const booksWithDetails = [
  {
    id: '4',
    title: 'Advanced Programming',
    details: 'Comprehensive guide',
    rating: '5',
    availability: 'high'
  }
];

xmlDoc.addObjectArrayItems(
  '//Books',
  booksWithDetails,
  {
    id: '@id',
    title: 'Title/text()',
    details: 'Details/Description/text()',  // Creates Details/Description
    rating: 'Rating/@stars',  // Creates Rating element with stars attribute
    availability: 'Availability/Level/text()'  // Creates nested structure
  },
  'Book'
);
```

### 12. `removeObjectArrayItems(itemXPath, conditionXPathOrMap, conditionValue?)`

**Purpose:** Remove items from array by condition

**Enhanced Features:**
- **Multiple Condition Support**: Can use map of conditions with AND logic
- **Flexible Condition Types**: Supports both single condition and multiple conditions
- **Smart Path Handling**: Handles relative and absolute paths

**Parameters:**
- `itemXPath`: XPath to items
- `conditionXPathOrMap`: Either single XPath string or map of conditions
- `conditionValue`: Value for single condition mode

**Examples:**
```typescript
// Remove specific book by ID (single condition)
xmlDoc.removeObjectArrayItems('//Book', '@id', '2');

// Remove all science books (single condition)
xmlDoc.removeObjectArrayItems('//Book', '@category', 'science');

// Remove out-of-stock books (single condition)
xmlDoc.removeObjectArrayItems('//Book', 'InStock/text()', 'false');

// Remove books with multiple conditions (map mode)
xmlDoc.removeObjectArrayItems('//Book', {
  '@category': 'fiction',
  'InStock/text()': 'false'
});
// This removes books that are both fiction AND out of stock

// Remove expensive books in specific category
xmlDoc.removeObjectArrayItems('//Book', {
  '@category': 'programming',
  'Price/text() > 40': '',  // XPath expression
  'InStock/text()': 'false'
});
```

## Utility Functions

### 13. `elementExists(xpath)`

**Purpose:** Check if element exists

**Enhanced Features:**
- **Explicit Result Type**: Uses `XPathResult.FIRST_ORDERED_NODE_TYPE`
- **Performance Optimized**: Fast existence checking

**Examples:**
```typescript
// Check if library has phone number
const hasPhone = xmlDoc.elementExists('//Phone');
// Result: true

// Check if there are fiction books
const hasFiction = xmlDoc.elementExists('//Book[@category="fiction"]');
// Result: true

// Check for non-existent element
const hasEmail = xmlDoc.elementExists('//Email');
// Result: false

// Check complex conditions
const hasExpensiveBooks = xmlDoc.elementExists('//Book[Price > 40]');
const hasDiscountedBooks = xmlDoc.elementExists('//Book[Discount]');
```

### 14. `countElements(xpath)`

**Purpose:** Count matching elements

**Examples:**
```typescript
// Count total books
const totalBooks = xmlDoc.countElements('//Book');
// Result: 2

// Count fiction books
const fictionCount = xmlDoc.countElements('//Book[@category="fiction"]');
// Result: 1

// Count staff members
const staffCount = xmlDoc.countElements('//Employee');
// Result: 1

// Count in-stock books
const inStockCount = xmlDoc.countElements('//Book[InStock="true"]');
// Result: 1

// Count expensive books
const expensiveCount = xmlDoc.countElements('//Book[Price > 30]');
```

### 15. `clone()`

**Purpose:** Create immutable copy for safe operations

**Examples:**
```typescript
// Create immutable workflow
const original = new XMLDocument(xmlString);
const modified = original.clone()
  .updateByXPath({ '//Info/@name': 'New Library' })
  .addObjectArrayItems('//Books', newBooks, mapping, 'Book');

// Original unchanged
console.log(original.getText('//Info/@name')); // "City Library"
console.log(modified.getText('//Info/@name'));  // "New Library"
```

### 16. `toString()`

**Purpose:** Serialize document back to XML string

**Examples:**
```typescript
// Get updated XML
const xmlString = xmlDoc.toString();

// Clean output (removes XML declaration)
const cleanXML = xmlDoc.toString();
// No <?xml version="1.0"?> declaration
```

### 17. `getDocument()`

**Purpose:** Access underlying DOM for advanced operations

**Examples:**
```typescript
// Advanced DOM operations
const dom = xmlDoc.getDocument();
const customElement = dom.createElement('CustomElement');
const booksContainer = dom.querySelector('Books');
booksContainer?.appendChild(customElement);
```

## Advanced Patterns

### Complex Workflows
```typescript
// Multi-step business workflow
const result = xmlDoc
  // Step 1: Update library info
  .updateByXPath({
    '//Info/@name': 'Modern Library',
    '//Info/@established': '2025'
  })
  // Step 2: Add new books
  .addObjectArrayItems('//Books', [
    {
      id: '3',
      category: 'technology',
      title: 'AI Fundamentals',
      author: 'Tech Expert',
      price: '55.00',
      currency: 'USD',
      inStock: 'true'
    }
  ], bookMapping, 'Book')
  // Step 3: Update pricing for fiction books
  .updateObjectArrayItems(
    '//Book[@category="fiction"]',
    { 'Price/text()': '19.99' }
  )
  // Step 4: Remove out-of-stock books
  .removeObjectArrayItems('//Book', 'InStock/text()', 'false');

// Get final result
const finalXML = result.toString();
```

### Conditional Operations
```typescript
// Update only if condition is met
if (xmlDoc.elementExists('//Book[InStock="false"]')) {
  xmlDoc.updateObjectArrayItems(
    '//Book[InStock="false"]',
    { 'InStock/text()': 'true' }
  );
}

// Add items only if container exists
if (xmlDoc.elementExists('//Books')) {
  xmlDoc.addObjectArrayItems('//Books', newBooks, bookMapping, 'Book');
}

// Conditional pricing strategy
const highPriceCount = xmlDoc.countElements('//Book[Price > 40]');
if (highPriceCount > 0) {
  xmlDoc.updateObjectArrayItems(
    '//Book[Price > 40]',
    { 'Discount/@percentage': '15' }
  );
}
```

### Data Transformation Workflows
```typescript
// Read current state
const currentBooks = xmlDoc.readObjectArray('//Book', {
  id: '@id',
  category: '@category',
  price: 'number(Price/text())',
  inStock: 'InStock/text() = "true"'
});

// Apply business logic
const updatedBooks = currentBooks.map(book => ({
  ...book,
  price: (book.price * 1.1).toFixed(2), // 10% increase
  category: book.category === 'science' ? 'STEM' : book.category,
  inStock: book.category === 'fiction' ? 'true' : book.inStock
}));

// Update the XML with transformed data
xmlDoc.updateObjectArray('//Books', updatedBooks, {
  id: '@id',
  category: '@category',
  price: 'Price/text()',
  inStock: 'InStock/text()'
}, 'Book');
```

### Batch Processing
```typescript
// Process multiple documents
const documents = [xml1, xml2, xml3];
const results = documents.map(xmlString => {
  const doc = new XMLDocument(xmlString);

  return doc
    .updateByXPath({ '//Info/@lastModified': new Date().toISOString() })
    .updateObjectArrayItems('//Book[InStock="false"]', {
      'InStock/text()': 'true',
      'RestockDate/text()': new Date().toDateString()
    })
    .toString();
});
```

### Inventory Management System
```typescript
class InventoryManager {
  private xmlDoc: XMLDocument;

  constructor(inventoryXML: string) {
    this.xmlDoc = new XMLDocument(inventoryXML);
  }

  // Add new products
  addProducts(products: Array<{id: string, name: string, price: number, stock: number}>) {
    return this.xmlDoc.addObjectArrayItems('//Products', products, {
      id: '@id',
      name: 'Name/text()',
      price: 'Price/text()',
      stock: 'Stock/@quantity'
    }, 'Product');
  }

  // Update stock levels
  updateStock(productId: string, newStock: number) {
    return this.xmlDoc.updateObjectArrayItems(
      '//Product',
      { 'Stock/@quantity': newStock.toString() },
      '@id',
      productId
    );
  }

  // Apply discount to category
  applyDiscount(category: string, percentage: number) {
    return this.xmlDoc.updateObjectArrayItems(
      `//Product[@category="${category}"]`,
      { 'Discount/@percentage': percentage.toString() }
    );
  }

  // Remove discontinued products
  removeDiscontinued() {
    return this.xmlDoc.removeObjectArrayItems(
      '//Product',
      'Status/text()',
      'discontinued'
    );
  }

  // Generate report
  generateReport() {
    return this.xmlDoc.readObject({
      totalProducts: 'count(//Product)',
      totalValue: 'sum(//Product/Price/text())',
      inStock: 'count(//Product[Stock/@quantity > 0])',
      categories: 'count(distinct-values(//Product/@category))'
    });
  }

  // Get final XML
  toXML(): string {
    return this.xmlDoc.toString();
  }
}

// Usage
const inventory = new InventoryManager(inventoryXML);
inventory
  .addProducts([{id: '101', name: 'Laptop', price: 999, stock: 10}])
  .updateStock('101', 8)
  .applyDiscount('electronics', 10)
  .removeDiscontinued();

const report = inventory.generateReport();
const finalXML = inventory.toXML();
```

### Configuration Management
```typescript
class ConfigManager {
  private config: XMLDocument;

  constructor(configXML: string) {
    this.config = new XMLDocument(configXML);
  }

  // Get environment-specific settings
  getEnvironmentConfig(env: string) {
    return this.config.readObject({
      database: `//Environment[@name="${env}"]/Database/ConnectionString/text()`,
      apiKey: `//Environment[@name="${env}"]/ApiKey/text()`,
      logLevel: `//Environment[@name="${env}"]/Logging/@level`,
      features: `//Environment[@name="${env}"]/Features/Feature/@enabled`
    });
  }

  // Update feature flags
  updateFeatures(env: string, features: Record<string, boolean>) {
    Object.entries(features).forEach(([feature, enabled]) => {
      this.config.updateObjectArrayItems(
        `//Environment[@name="${env}"]/Features/Feature`,
        { '@enabled': enabled.toString() },
        '@name',
        feature
      );
    });
    return this;
  }

  // Add new environment
  addEnvironment(env: string, settings: any) {
    const environments = [{
      name: env,
      database: settings.database,
      apiKey: settings.apiKey,
      logLevel: settings.logLevel
    }];

    return this.config.addObjectArrayItems('//Environments', environments, {
      name: '@name',
      database: 'Database/ConnectionString',
      apiKey: 'ApiKey',
      logLevel: 'Logging/@level'
    }, 'Environment');
  }
}
```

## Error Handling

### Comprehensive Error Handling
```typescript
class SafeXMLProcessor {
  private xmlDoc: XMLDocument | null = null;
  private errors: string[] = [];

  constructor(xmlString: string) {
    try {
      this.xmlDoc = new XMLDocument(xmlString);
    } catch (error) {
      this.errors.push(`Failed to parse XML: ${error.message}`);
    }
  }

  // Safe reading with validation
  safeRead(mapping: XPathMapping): Record<string, any> | null {
    if (!this.xmlDoc) {
      this.errors.push('Document not initialized');
      return null;
    }

    try {
      // Validate required elements exist
      const requiredPaths = Object.values(mapping);
      const missingPaths = requiredPaths.filter(path =>
        !this.xmlDoc!.elementExists(path.replace('/text()', ''))
      );

      if (missingPaths.length > 0) {
        this.errors.push(`Missing required elements: ${missingPaths.join(', ')}`);
      }

      return this.xmlDoc.readObject(mapping);
    } catch (error) {
      this.errors.push(`Failed to read object: ${error.message}`);
      return null;
    }
  }

  // Safe update with rollback
  safeUpdate(updates: Record<string, any>): boolean {
    if (!this.xmlDoc) {
      this.errors.push('Document not initialized');
      return false;
    }

    // Create backup
    const backup = this.xmlDoc.clone();

    try {
      // Validate update paths exist
      const updatePaths = Object.keys(updates);
      const invalidPaths = updatePaths.filter(path => {
        const elementPath = path.replace('/text()', '').replace('/@[^/]*, '');
        return !this.xmlDoc!.elementExists(elementPath);
      });

      if (invalidPaths.length > 0) {
        this.errors.push(`Invalid update paths: ${invalidPaths.join(', ')}`);
        return false;
      }

      this.xmlDoc.updateByXPath(updates);
      return true;
    } catch (error) {
      // Rollback on error
      this.xmlDoc = backup;
      this.errors.push(`Update failed, rolled back: ${error.message}`);
      return false;
    }
  }

  // Get validation errors
  getErrors(): string[] {
    return [...this.errors];
  }

  // Clear errors
  clearErrors(): void {
    this.errors = [];
  }
}

// Usage with error handling
const processor = new SafeXMLProcessor(xmlString);

const data = processor.safeRead({
  name: '//Library/@name',
  bookCount: 'count(//Book)'
});

if (data) {
  console.log('Successfully read:', data);
} else {
  console.error('Errors:', processor.getErrors());
}
```

### Validation Patterns
```typescript
// Pre-operation validation
function validateBookXML(xmlDoc: XMLDocument): boolean {
  const requiredElements = [
    '//Library',
    '//Books',
    '//Info'
  ];

  return requiredElements.every(path => xmlDoc.elementExists(path));
}

// Schema validation
function validateBookStructure(xmlDoc: XMLDocument): string[] {
  const issues: string[] = [];

  // Check required attributes
  const booksWithoutId = xmlDoc.countElements('//Book[not(@id)]');
  if (booksWithoutId > 0) {
    issues.push(`${booksWithoutId} books missing ID attribute`);
  }

  // Check required elements
  const booksWithoutTitle = xmlDoc.countElements('//Book[not(Title)]');
  if (booksWithoutTitle > 0) {
    issues.push(`${booksWithoutTitle} books missing Title element`);
  }

  // Check data consistency
  const invalidPrices = xmlDoc.countElements('//Book[not(number(Price/text()) > 0)]');
  if (invalidPrices > 0) {
    issues.push(`${invalidPrices} books have invalid prices`);
  }

  return issues;
}

// Usage
const xmlDoc = new XMLDocument(xmlString);

if (!validateBookXML(xmlDoc)) {
  throw new Error('Invalid XML structure');
}

const issues = validateBookStructure(xmlDoc);
if (issues.length > 0) {
  console.warn('Validation issues:', issues);
}
```

### Transaction-like Operations
```typescript
class XMLTransaction {
  private snapshots: XMLDocument[] = [];
  private current: XMLDocument;

  constructor(xmlDoc: XMLDocument) {
    this.current = xmlDoc.clone();
  }

  // Create checkpoint
  checkpoint(): this {
    this.snapshots.push(this.current.clone());
    return this;
  }

  // Rollback to last checkpoint
  rollback(): this {
    if (this.snapshots.length > 0) {
      this.current = this.snapshots.pop()!;
    }
    return this;
  }

  // Execute operation with automatic rollback on error
  safeExecute(operation: (doc: XMLDocument) => XMLDocument): boolean {
    this.checkpoint();

    try {
      this.current = operation(this.current);
      return true;
    } catch (error) {
      this.rollback();
      console.error('Operation failed, rolled back:', error);
      return false;
    }
  }

  // Commit changes
  commit(): XMLDocument {
    this.snapshots = []; // Clear checkpoints
    return this.current;
  }
}

// Usage
const transaction = new XMLTransaction(xmlDoc);

const success = transaction.safeExecute(doc =>
  doc
    .updateByXPath({ '//Info/@name': 'New Name' })
    .addObjectArrayItems('//Books', newBooks, mapping, 'Book')
);

if (success) {
  const result = transaction.commit();
  console.log('Transaction committed');
} else {
  console.log('Transaction rolled back');
}
```

## Best Practices

### 1. XPath Guidelines
- **Use Specific Paths**: Prefer specific paths over generic ones
  ```typescript
  // Good
  '//Book[@id="1"]/Title/text()'

  // Avoid
  '//Title/text()'
  ```

- **Leverage Predicates**: Use conditions to filter precisely
  ```typescript
  // Efficient filtering
  '//Book[@category="fiction" and Price < 30]'

  // Better than multiple operations
  '//Book[@category="fiction"]' + separate price check
  ```

- **Use Absolute Paths When Possible**: They're more reliable
  ```typescript
  // Reliable
  '//Library/Books/Book'

  // Can be ambiguous
  '//Book'
  ```

### 2. Performance Optimization
```typescript
// Efficient: Parse once, operate many times
const xmlDoc = new XMLDocument(xmlString);
const title1 = xmlDoc.getText('//Book[1]/Title/text()');
const title2 = xmlDoc.getText('//Book[2]/Title/text()');

// Inefficient: Multiple parsing
const title1 = new XMLDocument(xmlString).getText('//Book[1]/Title/text()');
const title2 = new XMLDocument(xmlString).getText('//Book[2]/Title/text()');

// Batch operations efficiently
xmlDoc
  .updateByXPath(multipleUpdates)
  .updateObjectArrayItems(itemPath, itemUpdates)
  .addObjectArrayItems(containerPath, newItems, mapping, 'Item');

// Use specific XPath result types for better performance
const result = xmlDoc.getText('count(//Book)'); // Automatic optimization
```

### 3. Memory Management
```typescript
// Use clone() for immutable operations
const original = new XMLDocument(xmlString);
const modified = original.clone().updateByXPath(updates);

// Clear references when done
let xmlDoc: XMLDocument | null = new XMLDocument(xmlString);
// ... operations
xmlDoc = null; // Allow garbage collection

// Process large datasets in chunks
const largeBookArray = [...]; // 1000+ books
const chunks = chunkArray(largeBookArray, 100);
chunks.forEach(chunk => {
  xmlDoc.addObjectArrayItems('//Books', chunk, mapping, 'Book');
});
```

### 4. Type Safety and Interfaces
```typescript
// Define clear interfaces
interface Book {
  id: string;
  title: string;
  author: string;
  price: number;
  inStock: boolean;
}

interface LibraryData {
  name: string;
  established: number;
  books: Book[];
  statistics: {
    totalBooks: number;
    totalValue: number;
  };
}

// Use typed functions
function readLibrary(xmlDoc: XMLDocument): LibraryData {
  const basicInfo = xmlDoc.readObject({
    name: '//Info/@name',
    established: 'number(//Info/@established)'
  });

  const books = xmlDoc.readObjectArray('//Book', {
    id: '@id',
    title: 'Title/text()',
    author: 'Author/text()',
    price: 'number(Price/text())',
    inStock: 'InStock/text() = "true"'
  }) as Book[];

  const statistics = xmlDoc.readObject({
    totalBooks: 'count(//Book)',
    totalValue: 'sum(//Book/Price/text())'
  });

  return {
    ...basicInfo,
    books,
    statistics: {
      totalBooks: parseInt(statistics.totalBooks),
      totalValue: parseFloat(statistics.totalValue)
    }
  } as LibraryData;
}
```

### 5. Error Prevention
```typescript
// Always validate before operations
class XMLValidator {
  static validateStructure(xmlDoc: XMLDocument, requiredPaths: string[]): boolean {
    return requiredPaths.every(path => xmlDoc.elementExists(path));
  }

  static validateDataIntegrity(xmlDoc: XMLDocument): string[] {
    const issues: string[] = [];

    // Check for duplicate IDs
    const ids = xmlDoc.getTextArray('//Book/@id');
    const uniqueIds = new Set(ids);
    if (ids.length !== uniqueIds.size) {
      issues.push('Duplicate book IDs found');
    }

    // Check for invalid prices
    const invalidPrices = xmlDoc.countElements('//Book[not(number(Price/text()) >= 0)]');
    if (invalidPrices > 0) {
      issues.push(`${invalidPrices} books have invalid prices`);
    }

    return issues;
  }
}

// Use validation before operations
const xmlDoc = new XMLDocument(xmlString);

if (!XMLValidator.validateStructure(xmlDoc, ['//Library', '//Books'])) {
  throw new Error('Invalid XML structure');
}

const issues = XMLValidator.validateDataIntegrity(xmlDoc);
if (issues.length > 0) {
  console.warn('Data integrity issues:', issues);
}
```

### 6. Reusable Patterns
```typescript
// Create reusable mapping configurations
const BOOK_MAPPING = {
  id: '@id',
  category: '@category',
  title: 'Title/text()',
  author: 'Author/text()',
  price: 'number(Price/text())',
  currency: 'Price/@currency',
  inStock: 'InStock/text() = "true"'
} as const;

const LIBRARY_MAPPING: XMLObjectMapping = {
  info: {
    xpath: '//Info',
    type: 'text'
  },
  books: {
    xpath: '//Books',
    type: 'array',
    arrayItemXPath: '//Book',
    arrayItemMapping: BOOK_MAPPING
  }
} as const;

// Create utility functions
function updateBookPrices(xmlDoc: XMLDocument, priceMultiplier: number): XMLDocument {
  const books = xmlDoc.readObjectArray('//Book', BOOK_MAPPING);
  const updatedBooks = books.map(book => ({
    ...book,
    price: (book.price * priceMultiplier).toFixed(2)
  }));

  return xmlDoc.updateObjectArray('//Books', updatedBooks, BOOK_MAPPING, 'Book');
}

function filterBooksByCategory(xmlDoc: XMLDocument, category: string): XMLDocument {
  return xmlDoc.removeObjectArrayItems('//Book', '@category', category);
}
```

### 7. Testing Strategies
```typescript
// Unit test XPath expressions
describe('XPath expressions', () => {
  const testXML = `<Library>...</Library>`;
  const xmlDoc = new XMLDocument(testXML);

  test('should read book count correctly', () => {
    expect(xmlDoc.getText('count(//Book)')).toBe('2');
  });

  test('should find fiction books', () => {
    const fictionBooks = xmlDoc.getTextArray('//Book[@category="fiction"]/Title/text()');
    expect(fictionBooks).toContain('The Great Novel');
  });
});

// Integration tests for complex operations
describe('Library operations', () => {
  let xmlDoc: XMLDocument;

  beforeEach(() => {
    xmlDoc = new XMLDocument(libraryXML);
  });

  test('should add and retrieve new book', () => {
    const newBook = { id: '3', title: 'New Book', author: 'New Author' };

    xmlDoc.addObjectArrayItems('//Books', [newBook], BOOK_MAPPING, 'Book');

    const books = xmlDoc.readObjectArray('//Book', BOOK_MAPPING);
    expect(books).toContainEqual(expect.objectContaining(newBook));
  });
});
```

This comprehensive guide covers all aspects of the enhanced XMLDocument class, providing both basic usage examples and advanced patterns for professional XML processing in TypeScript applications.


