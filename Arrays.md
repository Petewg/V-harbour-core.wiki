**:back: [[Functions-by-category]]**   
## <sup>Arrays handling functions.</sup>

* **AAdd( `<aArray>, <xValue>` ) *➜* xValue**     
adds an element to the end of `<aArray>` and assigns the value `<xValue>` to this new element.

* **AClone( `<aSource>` ) *➜* aDuplicate**       
duplicates an array. Works with multidimensional arrays.

* **ACopy(`<aSource>, <aTarget>, [<nStart>], [<nCount>], [<nTagetPos>]`) *➜* aTarget**       
copy elements from a source array into a target array. Operates only on one-dimensional arrays.

* **ADel(`<aArray>, <nPosition>`) *➜* aArray**       
deletes the element at position `<nPosition>` from the array `<aArray>`. All subsequent elements are shifted up by one position so that the last element contains the value `NIL`.   
See also **hb_ADel()** (further down this page).

* **<a name="aeval"></a>AEval(`<aArray>, <bBlock>, [<nStart>], [<nCount>]`) *➜* aArray**       
Evaluates the `<bBlock>` for each `<aArray>` element, starting from `<nStart>` until `<nCount>` elements have been reached. Default values for `<nStart>/<nCount>` optional parameters: `<nStart>` = 1, `<nCount>` = Len( aArray ) (i.e. all elements).

* **AFill(`<aArray>, <xValue>, [<nStart>], [<nCount>]`) *➜* aArray**       
assigns the value of `<xValue>` to the `<nCount>` elements, beginning at position `<nStart>`. Multi-dimensional arrays cannot be filled using 'AFill()'. Default values for `<nStart>/<nCount>` optional parameters: `<nStart>` = 1, `<nCount>` = Len( aArray ) (i.e. all elements).

* **AIns( `<aArray>, <nPosition>` ) *➜* aArray**       
Inserts a new element at `<nPosition>` into the array `<aArray>`. All subsequent elements are shifted down by one position so that the last element is lost. The number of elements remain unchanged. See `hb_AIns()` which allows auto-sizing of array.   
See also **hb_AIns()** (further down this page).

* **Array( `<nDim1> [, <nDimN,...>]` ) *➜* aArray**       
returns an array dimensioned according to the passed parameters. All elements of the array contain the value `NIL`.

* **AScan( `<aArray>, <xSearch>, [<nStart>], [<nCount>]` ) *➜* nStoppedAt**       
search into `<aArray>` for `<xSearch>` value starting from `<nStart>` up to `<nCount>]`. (default values are: `nStart=1`, `nCount=All elements`).      
returns the position of element that matches the searched value or `0` if no match is found.   
See also **hb_AScan()** (further down this page).

* **ASize(`<aArray>, <nLength>`) *➜* aArray**       
dynamically increases or decreases the size of `<aArray>` to `<nLength>` elements. 
When the array is enlarged, new elements are added to the end of `<aArray>` and are initialized with `NIL`. 
When the number of elements is decreased, elements are removed from the end of `<aArray` and their values are lost.
returns reference to sized array.

* **ASort( `<aArray>, [<nStart>], [<nCount>], [<bSort>]` ) *➜* aArray**       
sorts an array entirely or partially. If the code block `<bSort>` is omitted, the function expects `<aArray>` to be a one dimensional array containing simple data types.   
**NOTES:**  1) Sorting is **case sensitive** for character elements. 2) Logical value `.F.` is considered smaller than `.T.`

* **ATail(`<aArray>`) *➜* xValue**       
returns the value stored in the last element of `<aArray>`.    

* **hb_ADel(`<aArray> [, <nPos>, <lAutoSize>]`) *➜* aArray**     
Deletes the value at position `<nPos>` of array `<aArray>` moving all the following values to the previous position.    If `<lAutoSize>` is .T., then the last element is deleted and the size of the array is decreased by one, otherwise `NIL` will be stored in the last element of the array, as in 'ADel()'. Default values for optional parameters: `<nPos>` = 1, `<lAutoSize>` = .F. 

* **hb_AIns(`<aArray> [, <nPos>, <uValue>, <lAutoSize>]` ) *➜* aArray**    
Inserts `<uValue>` in the `<nPos>` position of the array, moving all the items to the next position. If `<lAutoSize>` is .T., a new element will be added, making room for the previous last element, else the size of `<aArray>` won't change and the last item of `<aArray>` will be lost. Default values for optional parameters: `<nPos>` = 1, `<uValue>` = NIL, `<lAutoSize>` = .F. 

* **hb_AScan(`<aArray>, <uValue> [, <nStart>, <nCount>, <lExact> ]`) *➜* nPosition**     
Scans (left to right) for `<uValue>` into `<aArray>` and returns `nPosition` of found or `zero` if nothing found. If `<lExact>` is given, overrides the `_SET_EXACT` setting. *Case sensitive* on string search.  
**Note:** In hb 3.4 (Viktor's fork) there is a [**hb_AScanI()**](https://github.com/vszakats/harbour-core/blob/c05b28666f94ddfc2ea6c2ea72806d9590fcf3e1/src/vm/arrayshb.c#L288) which is same as hb_AScan() but with case-insensitive string comparison. 

* **hb_RAScan( `<aArray>, <uValue> [, <nStart>, <nCount>, <lExact>]` ) *➜* nPosition**     
scans (right to left) for `<uValue>` into `<aArray>` and returns `<nPosition>` of found or `<zero>` if nothing found.

---
   * ### See also [Hash Arrays](https://github.com/Petewg/V-harbour-core/wiki/hb_H)
---

**:back: [[Functions-by-category]]**