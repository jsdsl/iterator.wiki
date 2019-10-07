## Table of Contents

 - [Structure](#structure)
 - [Documentation](#documentation)
   - [`AbstractIterator`](#abstractiterator)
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

#### `AbstractIterator`

An abstract implementation of the JSDSL [`Iterator`](https://github.com/jsdsl/iterator/wiki/Iterator#iterator) interface.

**Implements/Overrides** [`Iterator`](https://github.com/jsdsl/iterator/wiki/Iterator#iterator)

**Type Parameters**:
 - **E** The type of the elements that will be iterated over by a given instance of this class.

```typescript
abstract class AbstractIterator<E> implements Iterator<E> { ... }
```

---

#### `#hasNext`

Returns true if a call to [`#next`](#next) would return a valid and meaningful result after calling this method.

A 'valid and meaningful result' entails that the result is an actual element of the underlying structure that this AbstractIterator is iterating over. This is to help distinguish from undefined values that were actually present in the underlying structure versus the undefined value that is returned from [`#next`](#next) when all other valid results are exhausted.

**Implements/Overrides** [`Iterator#hasNext`](https://github.com/jsdsl/iterator/wiki/Iterator#hasnext)

**Parameters**:
 - _None_

**Returns** true if a call to [`#next`](#next) would return a valid and meaningful result.

```typescript
public abstract hasNext(): boolean;
```

---

#### `#next`

Returns the next element this AbstractIterator has to iterate over, over undefined if there are no more valid element to return.

**Implements/Overrides** [`Iterator#next`](https://github.com/jsdsl/iterator/wiki/Iterator#next)

**Parameters**:
 - _None_

**Returns** The next element this Iterator has to iterate over, over undefined if there are no more valid element to return.

```typescript
public abstract next(): E | undefined;
```

---

#### `#forEach`

Performs the specified action for all of the remaining elements in this AbstractIterator.

**Implements/Overrides** [`Iterator#forEach`](https://github.com/jsdsl/iterator/wiki/Iterator#foreach)

**Parameters**:
 - **callback** The action to perform on the remaining elements of this AbstractIterator.
 
**Returns** Void.

```typescript
public forEach(callback: (element: E) => any): void { ... }
```

---

#### `#remove`

Removes and returns the last element returned by the [`#next`](#next) method from the underlying data structure.

Note if this method is not overridden in implementing child classes, the `#remove` method will throw an error, with a
warning that the method is not supported for the current implementation.

**Implements/Overrides** [`Iterator#remove`](https://github.com/jsdsl/iterator/wiki/Iterator#remove)

**Parameters**:
 - _None_

**Returns** The last element returned by the [`#next`](#next) method.

```typescript
public remove(): E | undefined { ... }
```

---

#### `#reset`

Resets this AbstractIterator back to it's initial position, readying it to iterate over the underlying collection from the 'beginning' again.

Note if this method is not overridden in implementing child classes, the `#reset` method will throw an error, with a warning that the method is not supported for the current implementation.

**Implements/Overrides** [`Iterator#reset`](https://github.com/jsdsl/iterator/wiki/Iterator#reset)

**Parameters**:
 - _None_

**Returns** Void.

```typescript
public reset(): void { ... }
```

---

#### `#[Symbol.iterator]`

Returns an instance of an IterableIterator that allows 'this' to be iterable using the baked-in 'for...of'
syntax, rather than more verbose iteration (i.e. using a 'while' loop).

**Implements/Overrides** [`Iterator#[Symbol.iterator]`](https://github.com/jsdsl/iterator/wiki/Iterator#symboliterator)

**Parameters**:
 - _None_

**Returns** An instance of an IterableIterator.

```typescript
public [Symbol.iterator](): IterableIterator<E> { ... }
```

---

#### `#getIterableIterator`

This method is simply an ease-of-understanding alias method for the [`#[Symbol.iterator]`](#symboliterator) method.

**Implements/Overrides** [`Iterator#getIterableIterator`](https://github.com/jsdsl/iterator/wiki/Iterator#getiterableiterator)

**Parameters**:
 - _None_

**Returns** An instance of an IterableIterator.

**See** [`AbstractIterator#[Symbol.iterator]`](#symboliterator)

```typescript
public getIterableIterator(): IterableIterator<E> { ... }
```