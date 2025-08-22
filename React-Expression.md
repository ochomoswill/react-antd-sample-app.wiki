# Expression Tools Documentation

A comprehensive guide to the **Expression Highlighter** and **Expression Editor** components for building and highlighting calculation expressions.

## 📋 Table of Contents

1. [Overview](#overview)
2. [Expression Highlighter](#expression-highlighter)
3. [Expression Editor](#expression-editor)
4. [Highlighting Rules](#highlighting-rules)
5. [API Reference](#api-reference)
6. [Integration Guide](#integration-guide)
7. [Examples](#examples)
8. [Troubleshooting](#troubleshooting)

---

## Overview

The Expression Tools suite consists of two main components:

- **Expression Highlighter**: Displays syntax-highlighted expressions in a read-only format
- **Expression Editor**: A full-featured code editor with real-time syntax highlighting and editing capabilities

Both components share a modular highlighting system that can be easily extended with custom rules.

---

## Expression Highlighter

### Purpose
The Expression Highlighter displays calculation expressions with syntax highlighting in a table format. Perfect for displaying formulas, showing expression previews, or documentation.

### Key Features
- ✅ **Read-only display** of highlighted expressions
- ✅ **Toggleable highlighting rules** for different syntax elements
- ✅ **Custom expression testing** with live preview
- ✅ **Modular rule system** for easy extension

### Basic Usage

```typescript
import { TaxExpressionHighlighter } from './expression-highlighter';

// Simply render the component
<TaxExpressionHighlighter />
```

### Interactive Controls

#### Highlighting Rules Panel
- **Toggle individual rules** on/off using checkboxes
- **Real-time preview** updates as you toggle rules
- **Visual color coding** shows each rule's highlight color

#### Custom Expression Testing
- **Input area** for testing your own expressions
- **Live highlighting** updates as you type
- **Sample expressions** provided for quick testing

### Use Cases
- **Documentation**: Display calculation formulas in help docs
- **Expression preview**: Show how expressions will be highlighted
- **Rule testing**: Test highlighting rules before using in editor
- **Read-only displays**: Show expressions without editing capability

---

## Expression Editor

### Purpose
The Expression Editor is a full-featured code editor specifically designed for building calculation expressions with real-time syntax highlighting.

### Key Features
- ✅ **Real-time syntax highlighting** as you type
- ✅ **Field reference insertion** with one-click buttons
- ✅ **Expression export** functionality
- ✅ **Cursor position tracking** and statistics
- ✅ **Tab indentation** support
- ✅ **Synchronized scrolling** between text and highlights

### Basic Usage

```typescript
import { ExpressionEditorDemo } from './expression-editor';

// Render the complete editor with controls
<ExpressionEditorDemo />
```

### Component Sections

#### 1. Field References Panel
**Purpose**: Quick insertion of field references at cursor position

- **Field buttons**: Click any field to insert `[Field Name]` at cursor
- **Smart positioning**: Cursor automatically moves after inserted field
- **Available fields**: Pre-configured list of common payroll fields
- **Custom fields**: Easily add more fields to the list

```typescript
const availableFields = [
  'Taxable Pay', 'Base Salary', 'Gross Pay', 'Net Pay',
  'Overtime Hours', 'Commission Rate', 'Department',
  // ... add more as needed
];
```

#### 2. Highlighting Rules Panel
**Purpose**: Control which syntax elements are highlighted

- **Rule toggles**: Enable/disable individual highlighting rules
- **Live preview**: Changes apply immediately to the editor
- **Color indicators**: Each rule shows its highlight color
- **Sample expressions**: Pre-built expressions to test with

#### 3. Code Editor
**Purpose**: Main editing area with syntax highlighting

**Editor Features**:
- **Syntax highlighting**: Real-time highlighting as you type
- **Tab indentation**: Press Tab to add 2-space indentation
- **Focus indicators**: Blue border when editor is focused
- **Scroll synchronization**: Highlighting layer follows scroll position
- **Transparent input**: Allows highlighting to show through

**Statistics Bar**:
- **Lines**: Number of lines in expression
- **Characters**: Total character count
- **Words**: Word count (space-separated)
- **Cursor**: Current cursor position

#### 4. Export Functionality
**Purpose**: Extract expression data for external use

- **Export button**: Downloads expression as `.txt` file
- **Console logging**: Logs both raw and highlighted expression data
- **Data formats**: Provides both string and structured data

### Advanced Usage

#### Programmatic Control

```typescript
// Get editor reference
const editorRef = useRef<HTMLTextAreaElement>(null);

// Insert field reference programmatically
if (editorRef.current) {
  (editorRef.current as any).insertFieldReference('Employee ID');
}

// Get expression data
const rawExpression = (editorRef.current as any).getCalculationExpression();
const highlightedParts = (editorRef.current as any).getHighlightedExpression();
```

#### Custom Field Integration

```typescript
// Add custom fields to the available list
const customFields = [
  'Custom Field 1',
  'Special Rate',
  'Adjustment Amount'
];

// Use in field reference panel
{customFields.map(field => (
  <button onClick={() => insertFieldReference(field)}>
    [{field}]
  </button>
))}
```

---

## Highlighting Rules

### Default Rules

| Rule | Pattern | Color | Description | Example |
|------|---------|-------|-------------|---------|
| **Keywords** | Control flow words | Blue (#2563eb) | IF, AND, THEN, ELSEIF, etc. | `IF`, `THEN` |
| **Field References** | Square bracket content | Orange (#f97316) | Any text in `[brackets]` | `[Taxable Pay]` |
| **Numbers** | Numeric values | Purple (#9333ea) | Numbers and percentages | `24000`, `10%` |
| **Strings** | Quoted text | Green (#059669) | Text in quotes | `"Sales"` |
| **Functions** | Function names | Red (#dc2626) | Function followed by `(` | `Calculate(` |
| **Operators** | Math/logic operators | Brown (#7c2d12) | `+`, `-`, `*`, `/`, `==` | `>=`, `*` |

### Adding Custom Rules

```typescript
// Define a new highlighting rule
const customRule: HighlightRule = {
  name: 'comments',
  pattern: /\/\/.*$/gm,
  color: '#6b7280',
  description: 'Single line comments',
  example: '// Comments'
};

// Add to highlighter
highlighter.addRule(customRule);
```

### Rule Configuration

```typescript
interface HighlightRule {
  name: string;           // Unique identifier
  pattern: RegExp;        // Regex pattern to match
  color: string;          // Hex color code
  description: string;    // Human-readable description
  example: string;        // Example text for UI
}
```

---

## API Reference

### ExpressionHighlighter Class

#### Constructor
```typescript
new ExpressionHighlighter(rules?: HighlightRule[])
```

#### Methods
```typescript
// Add a new highlighting rule
addRule(rule: HighlightRule): void

// Remove a rule by name
removeRule(name: string): void

// Get all current rules
getRules(): HighlightRule[]

// Highlight text and return parts
highlight(text: string): HighlightedPart[]
```

### ExpressionEditor Component

#### Props
```typescript
interface ExpressionEditorProps {
  value: string;                                    // Current expression text
  onChange: (value: string) => void;               // Change handler
  placeholder?: string;                            // Placeholder text
  height?: string;                                 // Editor height (CSS)
  highlighter: ExpressionHighlighter;             // Highlighter instance
  onCursorPositionChange?: (position: number) => void; // Cursor change handler
}
```

#### Ref Methods
```typescript
// Insert field reference at cursor
insertFieldReference(fieldName: string): void

// Get raw expression string
getCalculationExpression(): string

// Get highlighted expression parts
getHighlightedExpression(): HighlightedPart[]
```

---

## Integration Guide

### Step 1: Import Components

```typescript
import { ExpressionHighlighter, ExpressionEditor } from './expression-tools';
```

### Step 2: Set Up State

```typescript
const [expression, setExpression] = useState('');
const [highlighter] = useState(new ExpressionHighlighter());
```

### Step 3: Basic Implementation

```typescript
function MyComponent() {
  return (
    <ExpressionEditor
      value={expression}
      onChange={setExpression}
      highlighter={highlighter}
      height="300px"
    />
  );
}
```

### Step 4: Advanced Integration

```typescript
function AdvancedComponent() {
  const editorRef = useRef<HTMLTextAreaElement>(null);
  
  const handleSave = () => {
    const expression = editorRef.current?.getCalculationExpression();
    // Save to database/API
  };
  
  const handleAddField = (fieldName: string) => {
    editorRef.current?.insertFieldReference(fieldName);
  };
  
  return (
    <div>
      <ExpressionEditor ref={editorRef} {...props} />
      <button onClick={handleSave}>Save Expression</button>
    </div>
  );
}
```

---

## Examples

### Basic Tax Calculation
```
IF [Taxable Pay] > 0 AND [Taxable Pay] <= 24000 THEN 
    [Taxable Pay] * 10% 
ELSEIF [Taxable Pay] > 24000 AND [Taxable Pay] <= 32333 THEN 
    (([Taxable Pay] - 24000) * 25%) + 2400 
ELSEIF [Taxable Pay] > 32333 THEN 
    (([Taxable Pay] - 32333) * 30%) + 4483.25
ENDIF
```

### Salary with Commission
```
IF [Department] = "Sales" THEN
    [Base Salary] + Calculate([Commission Rate] * [Sales Amount])
ELSEIF [Department] = "Management" THEN
    [Base Salary] + [Management Bonus]
ELSE
    [Base Salary]
ENDIF
```

### Performance-Based Bonus
```
CASE 
    WHEN [Performance Rating] >= 4.5 THEN [Salary] * 0.15
    WHEN [Performance Rating] >= 3.5 THEN [Salary] * 0.10
    WHEN [Performance Rating] >= 2.5 THEN [Salary] * 0.05
    DEFAULT [Salary] * 0.02
END
```

### Complex Overtime Calculation
```
IF [Hours Worked] > 40 THEN
    ([Regular Hours] * [Hourly Rate]) + 
    (([Hours Worked] - 40) * [Hourly Rate] * 1.5)
ELSE
    [Hours Worked] * [Hourly Rate]
ENDIF
```

---

## Troubleshooting

### Common Issues

#### 1. Highlighting Not Working
**Problem**: Text appears without syntax highlighting

**Solutions**:
- ✅ Check that highlighting rules are enabled
- ✅ Verify `ExpressionHighlighter` is passed to component
- ✅ Ensure rules array is not empty

#### 2. Field Insertion Not Working
**Problem**: Field reference buttons don't insert text

**Solutions**:
- ✅ Verify editor has focus before clicking field buttons
- ✅ Check that `ref` is properly connected to editor
- ✅ Ensure `insertFieldReference` method is available

#### 3. Export Function Not Working
**Problem**: Export button doesn't download file

**Solutions**:
- ✅ Check browser permissions for downloads
- ✅ Verify `getCalculationExpression` returns valid data
- ✅ Ensure `Blob` and `URL.createObjectURL` are supported

#### 4. Scroll Synchronization Issues
**Problem**: Highlighting doesn't follow scroll position

**Solutions**:
- ✅ Check that both text and highlight divs have same padding
- ✅ Verify `syncScroll` event listener is attached
- ✅ Ensure font family and line height match exactly

### Performance Optimization

#### Large Expressions
- ✅ Consider debouncing highlight updates for very large texts
- ✅ Limit the number of active highlighting rules
- ✅ Use `React.memo` for components that don't change frequently

#### Memory Management
- ✅ Remove event listeners in `useEffect` cleanup
- ✅ Avoid creating new highlighter instances unnecessarily
- ✅ Clear file URLs after download: `URL.revokeObjectURL(url)`

### Browser Compatibility

| Feature | Chrome | Firefox | Safari | Edge |
|---------|--------|---------|--------|------|
| Basic highlighting | ✅ | ✅ | ✅ | ✅ |
| File download | ✅ | ✅ | ✅ | ✅ |
| Scroll sync | ✅ | ✅ | ⚠️* | ✅ |
| Tab indentation | ✅ | ✅ | ✅ | ✅ |

*Safari may require additional CSS for perfect scroll synchronization

---

## Best Practices

### 1. Rule Management
- Keep highlighting rules simple and specific
- Test rules with various expression types
- Use descriptive names and examples for rules
- Consider performance impact of complex regex patterns

### 2. User Experience
- Provide clear visual feedback for actions
- Include helpful placeholder text and examples
- Show cursor position and document statistics
- Make field references easily discoverable

### 3. Data Handling
- Validate expressions before saving
- Provide clear error messages for invalid syntax
- Consider expression versioning for complex applications
- Implement undo/redo functionality for better UX

### 4. Accessibility
- Ensure sufficient color contrast for all highlighting
- Provide keyboard navigation for all features
- Include ARIA labels for screen readers
- Support high contrast mode and theme preferences

---

## Support

For additional help or feature requests:

1. **Check the examples** in this documentation
2. **Review the troubleshooting section** for common issues
3. **Examine the component source code** for implementation details
4. **Test with provided sample expressions** to verify functionality

The Expression Tools are designed to be flexible and extensible. Most customization needs can be addressed by adding new highlighting rules or extending the existing component interfaces.