## Table of Contents

 - [Structure](#structure)
 - [Documentation](#documentation)
   - [`Iterable`](#iterable)
   - [`#iterator`](#iterator)
   - [`#[Symbol.iterator]`](#symboliterator)

## Structure

TODO

## Documentation

#### `Iterable`

An interface representing some type that can be iterated over via a [`Iterator`](https://github.com/jsdsl/iterator/wiki/Iterator#iterator).

**Type Parameters**:
 - **E** The type of the elements that this Iterable holds/makes available for iteration.

```typescript
interface Iterable<E> { ... }
```

---

#### `#iterator`

Returns an iterator over the element contents of this Iterable.

**Parameters**:
 - _None_

**Returns** An iterator over the element contents of this Iterable.

```typescript
iterator(): Iterator<E>;
```

---

#### `#[Symbol.iterator]`

Returns an instance of an IterableIterator that allows 'this' to be iterable using the baked-in 'for...of' syntax, rather than more verbose iteration (i.e. using a 'while' loop).

**Parameters**:
 - _None_

**Returns** An instance of an IterableIterator.

```typescript
[Symbol.iterator](): IterableIterator<E>;
```