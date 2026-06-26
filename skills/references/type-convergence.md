# Type Convergence Rules

## Goal

Type definitions should express real domain differences, not duplicate the same shape under different names.

## When to Consider Type Convergence

Consider convergence when:

- two interfaces or types have the same fields and the same meaning
- multiple modules define the same business entity type
- a union, enum, or const map is repeated in more than one place
- runtime constants and type unions are maintained separately by hand
- a type name suggests a new concept but the structure and lifecycle are identical

## Allowed Differences

Separate types are allowed when they represent real differences in:

- lifecycle
- validation rules
- persistence shape
- transport shape
- UI form shape
- permission or visibility boundary

Do not collapse types that look similar but have different business meaning.

## Preferred Patterns

- Prefer deriving union types from runtime constants when both are needed.
- Prefer shared domain types when multiple modules use the same entity meaning.
- Use `Pick`, `Omit`, `Partial`, or focused mapped types when they clearly express a variant.
- Use branded types only when they add real safety.

## What Not to Do

Do not:

- create equivalent type aliases with different names
- copy the same interface into multiple modules
- create child interfaces with no new members or meaning
- wrap `string`, `number`, or `boolean` without adding constraints
- use complex type gymnastics when a simple explicit type is clearer
