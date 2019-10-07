## Table of Contents

 - [Structure](#structure)
 - [Documentation](#documentation)
   - [`Iterator`](#iterator)
   - [`#hasNext`](#hasnext)
   - [`#next`](#next)
   - [`#forEach`](#foreach)
   - [`#remove`](#remove)
   - [`#reset`](#reset)
   - [`#[Symbol.iterator]`](#symboliterator)
   - [`#getIterableIterator`](#getiterableiterator)

## Structure

TODO

## Documentation

#### `Iterator`

An interface representing the general form of a type that can iterate over some collection of elements of type E.

**Type Parameters**:
 - **E** The type of the elements that will be iterated over by a given instance of this class.

```typescript
interface Iterator<E> { ... }
```

---

#### `#hasNext`

Returns true if a call to [`#next`](#next) would return a valid and meaningful result after calling this method.

A 'valid and meaningful result' entails that the result is an actual element of the underlying structure that this AbstractIterator is iterating over. This is to help distinguish from undefined values that were actually present in the underlying structure versus the undefined value that is returned from [`#next`](#next) when all other valid results are exhausted.

**Parameters**:
 - _None_

**Returns** true if a call to [`#next`](#next) would return a valid and meaningful result.

```typescript
hasNext(): boolean;
```

---

#### `#next`

Returns the next element this Iterator has to iterate over, over undefined if there are no more valid element to return.

**Parameters**:
 - _None_

**Returns** The next element this Iterator has to iterate over, over undefined if there are no more valid element to return.

```typescript
next(): E | undefined;
```

---

#### `#forEach`

Performs the specified action for all of the remaining elements in this Iterator.

**Parameters**:
 - **callback** The action to perform on the remaining elements of this Iterator.
 
**Returns** Void.

```typescript
forEach(callback: (element: E) => any): void;
```

---

#### `#remove`

Removes and returns the last element returned by the [`#next`](#next) method from the underlying data structure.

**Parameters**:
 - _None_

**Returns** The last element returned by the [`#next`](#next) method.

```typescript
remove?(): E | undefined;
```

---

#### `#reset`

Resets this Iterator back to it's initial position, readying it to iterate over the underlying collection from
the 'beginning' again.

**Parameters**:
 - _None_

**Returns** Void.

```typescript
reset?(): void;
```

---

#### `#[Symbol.iterator]`

Returns an instance of an IterableIterator that allows 'this' to be iterable using the baked-in 'for...of'
syntax, rather than more verbose iteration (i.e. using a 'while' loop).

**Parameters**:
 - _None_

**Returns** An instance of an IterableIterator.

```typescript
[Symbol.iterator](): IterableIterator<E>;
```

---

#### `#getIterableIterator`

This method is simply an ease-of-understanding alias method for the [`#[Symbol.iterator]`](#symboliterator) method.

**Parameters**:
 - _None_

**Returns** An instance of an IterableIterator.

**See** [`Iterator#[Symbol.iterator]`](#symboliterator)

```typescript
getIterableIterator(): IterableIterator<E>;
```