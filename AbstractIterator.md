## Table of Contents

 - [Structure](#structure)
 - [Documentation](#documentation)
   - [`AbstractIterable`](#abstractiterable)
   - [`#iterator`](#iterator)
   - [`#[Symbol.iterator]`](#symboliterator)

## Structure

TODO

## Documentation

#### `AbstractIterable`

An abstract implementation of the JSDSL [`Iterable`](https://github.com/jsdsl/iterator/wiki/Iterable#iterable) interface.

**Implements/Overrides** [`Iterable`](https://github.com/jsdsl/iterator/wiki/Iterable#iterable)

**Type Parameters**:
 - **E** The type of the elements that this Iterable holds/makes available for iteration.

```typescript
abstract class AbstractIterable<E> implements Iterable<E> { ... }
```

---

#### `#iterator`

Returns an iterator over the element contents of this AbstractIterable.

**Implements/Overrides** [`Iterable#iterator`](https://github.com/jsdsl/iterator/wiki/Iterable#iterator)

**Parameters**:
 - _None_

**Returns** An iterator over the element contents of this AbstractIterable.

```typescript
public abstract iterator(): Iterator<E>;
```

---

#### `#[Symbol.iterator]`

Returns an instance of an IterableIterator that allows 'this' to be iterable using the baked-in 'for...of' syntax, rather than more verbose iteration (i.e. using a 'while' loop).

**Implements/Overrides** [`Iterable#[Symbol.iterator]`](https://github.com/jsdsl/iterator/wiki/Iterable#symboliterator)

**Parameters**:
 - _None_

**Returns** An instance of an IterableIterator.

```typescript
public [Symbol.iterator](): IterableIterator<E> { ... }
```