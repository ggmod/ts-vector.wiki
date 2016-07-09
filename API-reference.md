## Installation

Install it from NPM: 
```
npm install ts-vector
```

Importing:
```javascript
// with ES6 modules:
import { Vector } from 'ts-vector';
// or in Node:
const Vector = require('ts-vector').Vector;
```

Vector is a subclass of Array, and has all the functions and static fields of the native JavaScript array.

## API Reference

### Statistics

<b>min(): number</b><br/>
Returns the minimum value.

<b>max(): number</b><br/> 
Returns the maximum value.

<b>extent(): [number, number]</b><br/>
Returns the minimum and maximum values in an array of two items.

<b>mean(): number</b><br/>
Returns the arithmetic mean.

<b>variance(): number</b><br/>
Returns the unbiased sample variance. (divided by N-1 instead of N)

<b>std(): number</b><br/>
Returns the corrected sample standard deviation (sqaure root of the unbiased sample variance).

<b>mad(): number</b><br/>
Returns the mean absolute deviation.

<b>mode(): number</b><br/>
Returns the value that appears most often. (Usually only makes sense for array of integers).
If there is more than one result, returns the one that appears first in the array.

<b>argmin(): number</b><br/>
Returns the index of the minimum value. If the minimum value appears more than once in the array, returns the index of it's first occurrence.

<b>argmax(): number</b><br/>
Returns the index of the maximum value. If the maximum value appears more than once in the array, returns the index of it's first occurrence.

<b>median(): number</b><br/>
Returns the median.

<b>quantiles(q: number): Vector</b><br/>
Returns a Vector of the q-Quantiles of the array, including the min and max values. (q-Quantiles are the cutpoints dividing the range of a sample distribution into contiguous intervals with equal probabilities).
For example `v.quantiles(2)` would return a vector of `[min, median, max]`, dividing the values into two intervals.
The algorithm used for calculating the cutpoints is R-7, the same one that is used by both Excel and d3.js.

<b>histogram(options?: { min?: number, max?: number, bins?: number, binWidth?:number, probability?: boolean }): { x: Vector, y: Vector, dx: number }</b><br/>
Returns the distribution of the values in an object with an 'x' Vector containing the intervals, a 'dx' number containing the interval stepsize, and an 'y' Vector containing the heights of the intervals (The width of each bin is the same).
You can specify optional parameters for the histogram:
- min: The starting value of the first bin. The default value is the minimum of the array items.
- max: the ending value of the last bin. The default value is the maximum of the array items. (The max value is inclusive, even though the ending value of the other bins is not).
- bins: The number of bins. The default value depends on the square root of the number of samples.
- binWidth: The width of the bins. It overrides the bin count if specified.
- probability: Normalizes the result to a probability distribution. By default a frequency distrubution is used.

<b>stats(): {...}</b><br/>
Returns a summary of the statistical properties of the array.

<b>normalizeStats(): Vector</b><br/>
Normalizes the Vector by applying `(x - mean)/std`. Changes the current Vector, and returns a reference to itself.

<b>normalizeProba(): Vector</b><br/>
Normaizes the Vector to a probability distribution, so that the sum of values equals 1. Changes the current Vector, and returns a reference to itself.  


### Math

<b>sum(): number</b><br/>
Returns the sum of the values.

<b>product(): number</b><br/>
Returns the product of the values.

<b>sumOfSquares(): number</b><br/> 
Returns the sum of squares of the values.

<b>magnitude(): number</b><br/>
Returns the magnitude (length, Eucledian norm) of the vector.

<b>cumsum(): Vector</b><br/>
Returns the cumulative sum of the values. (Each item in the returned vector is the sum of all the previous items of the original Vector)

<b>diff(): Vector</b><br/>
Returns the difference of the adjacent values. The returned Vector has one less element than the source Vector.

<b>normalizeVector(): vector</b><br/>
Normaizes the Vector to a unit vector, so that its magnitude equals 1. Changes the current Vector, and returns a reference to itself.  

### Element counts

<b>toSet(): Set&lt;number&gt;</b><br/>
Returns a set containing the unique elements of the array.

<b>unique(): Vector</b><br/>
Returns a Vector with the duplicate elements filtered out from the source array. The ordering reflects the first occurrence of the elements in the source array.

<b>counts(): Map&lt;number, number&gt;</b><br/>
Returns the number of occurrencs for every element of the array. 

<b>count(item: number): number</b>
<br/>
<b>count(callback: (item: T, index: number, array: Vector) => boolean)): number</b><br/>
Returns the number of occurrences of the specified item, or the items staisfying the condition defined in a callback function. For example `v.count(5)` or `v.count(x => x > 0);`

### Overwritten Array methods

<b>sort()</b><br/>
Sorts the numbers by number value comparision, not by alphabetical order like the native JavaScript array sort.
 
<b>sortDesc()</b><br/>
Sorts the numbers by number value comparison in descending order

<b>some(callback?: (value: number, index: number, array: Vector) => boolean): boolean</b><br/>
Like the native JS function, but the callback becomes optional, so for examples on a Vector containing ones and zeros, `v.some()` can be used without a callback function, but `v.some(x => x > 0.5)` is still valid too.

<b>every(callback?: (value: number, index: number, array: Vector) => boolean): boolean</b><br/>
Like the native JS function, but the callback becomes optional, same as with 'some'.

### Indexing

<b>first: number</b><br/>
first item of the array, undefined if empty

<b>last: number</b><br/>
last item of the array, undefined if empty

<b>head(n?: number): Vector</b><br/>
Returns the first n items of the array.

<b>tail(n?: number): Vector</b><br/>
Returns the last n items of the array.

<b>range(start?: number, end?: number, step?: number): Vector</b><br/>
Returns the specified range of the array. 'start' defaults to 0, 'end' to the size of the array, 'step' to 1. If 'start' and 'end' are negative, they are counted from the end of the array. If 'step' is negative, the result contains the range in reverse order.

<b>permute(indexes: number[]): Vector</b><br/>
Returns the values of the array in the order specified by the indexes. The indexes doesn't have to contain every index of the source array, and it can contain duplicates, or negative values (which are counted from the end of the array).

### Utils

<b>shuffle()</b><br/>
Shuffles the array in-place.

<b>each(callback: (item: T, index: number, array: Vector) => void): Vector</b><br/>
Like forEach, but returns the array.

<b>transform(callback: (item: T, index: number, array: Vector) => T): Vector</b><br/>
Like map, but changes the source array instead of creating a copy.

<b>fillBy(callback: (index: number, array: Vector) => T)</b><br/>
Like fill, but uses a function to fill the array. Example: `new Vector(4).fillBy(i => i*i); // [0,1,4,9]`

<b>padStart(length: number, value?: T): Vector</b><br/>
<b>padEnd(length: number, value?: T): Vector</b><br/>
Extends the array if it's smaller than the specified length, and fills the new places with the specified value. Returns the modified array.

<b>equals(array: number[]): boolean</b><br/>
Returns true, if the two arrays have the same size, and all of their items are equal (===). The sub-class of the arrays doesn't matter, a Vector can be equal to a native Array.

<b>copy(): Vector</b><br/>
Returns a copy of the Vector.

### Static constructors:

<b>Vector.range(start: number, stop?: number, step?: number): Vector</b>
<br/>
<br/>
<b>Vector.linspace(start: number, stop: number, num?: number, excludeEnd?: boolean): Vector</b>
<br/>
<br/>
<b>Vector.logspace(start: number, stop: number, num?: number, excludeEnd?: boolean, base?: number): Vector</b> 

### Operators:

<b>dot(v: number[]): number</b><br/>
The special 'dot product' operator accepts a number array and returns a number.

<b>..operator..(param: number): Vector</b><br/>
<b>..operator..(param: number[]): Vector</b><br/>
All of the following operators accept either a number or another numeric array as an input, for example `v.add(2)` or `v.add([1,2,3])`. Each operator function has a static version too, that can be used if the left side of the operation is not a Vector: `Vector.add(1, v)` or `Vector.add([1,2,3], v)`.
The operations return a new Vector, but some of them have versions that modify the source Vector without creating a new one, like `v.addSelf([1,2,3])` which would be the equivalent of using '+='. 
The comparator operators return number arrays with the values 0 and 1, not booleans.

| operator  | function name |
| ------------- | ------------- |
| + | add |
| - |	subtract |
| * | multiply |
| / | divide |
| ** | pow |
| += | addSelf |
| -= | subtractSelf |
| \*= | multiplySelf |
| /= | divideSelf |
| \*\*= | powSelf |
| && | and |
| \|\| | or  |
| < | lessThan |
| > | moreThan |
| <= | lessOrEqualThan |
| >= | moreOrEqualThan |
| === | equal |
| !== | notEqual |
