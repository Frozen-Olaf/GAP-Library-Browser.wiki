# The search in the browser generally consists of the following three types:
###  1. Method: search GAP methods by a combination of method name and GAP filters that are applicable to the arguments.
###  2. Operation: search a GAP operation by name, which returns all the methods under that operation.
###  3. Filter: search a number of GAP filters, which returns the methods, for each of which, the argument filters in union are equivalent to the input filters.

***

### More specifically on Searching Method (type 1)

#### Standard Input Format
This is for the case where you only want to use the top main search bar to enter all the input, or when you are performing a search elsewhere than the home page.

#### If you only want to search for methods whose arguments altogether are under certain filters:
> (~)method_name{filter1, filter2, filter3, filter4}

#### If you would like to impose an order on the filters with respect to method argument:
> (~)method_name{[arg1_filter1, arg1_filter2], [arg2_filter1, arg2_filter2], ...}

#### Note:
The presence of `~` symbol (optional) indicates that the results should have the name only containing the input pattern, not starting with it.

<br/>

#### Using graphical user interface:

<img width="912" alt="Screenshot 2023-01-19 at 21 26 21" src="https://user-images.githubusercontent.com/114816107/213565626-1049249b-b9b4-4deb-9bcc-12ced52ceb70.png">

In the top search bar, type in the `(~)method_name`, and then you can specify the filters for a particular argument of the method in the corresponding column. Tick the `Superset` check box if you are searching for methods that have a superset of filters applicable.

#### Note:
The search input should not have jump in argument, in other words, there shouldn't be any empty column in between filled columns.<br/>
For example, if you would like to search for methods that have certain filters applicable to argument 1 and 4, then it is expected that the columns 2 and 3 are NOT left empty (i.e., should have `...` in the input or the `Superset` check box ticked). However, columns after 4 can be left empty.


***

### Subset Symbol `...`
If user enters `...` as part of their input, then it indicates that the results should be a superset of what is expected from the input. This is only applicable when the user is searching Method or Filter (type 1 or 3).

For example: 
When searching the filters: 
> IsExtLElement, IsExtRElement, IsMultiplicativeElement, IsMultiplicativeElementWithOne 

it will return all the methods whose arguments can apply these exact filters,
whereas when searching:
> IsExtLElement, IsExtRElement, IsMultiplicativeElement, IsMultiplicativeElementWithOne, ...

it will return all the methods whose arguments **altogether** apply at least these filters.

<br/>

#### For searching Method (type 1):
  
**1. Search for methods which take more arguments than the number specified, based on the imposed order.
In this case, subset symbol is required to be put at the end of the input.**
> method_name{[arg1_filter1, arg1_filter2], [arg2_filter1, arg2_filter2], ...}
   
**2. For each argument of the method, specify if the browser should search for methods that have a superset of filters applicable to this argument.**
> method_name{[arg1_filter1, ...], [arg2_filter1, ...]}

**3. Bypass certain arguments of the method when searching.**
> method_name{[...], [arg2_filter1, arg2_filter2, arg2_filter3, ...], [...], ...}

**4. Bypass method name by entering `...` as the method name when searching.**
> ...{filter1, filter2, filter3, ...}

or,

> ...{[arg1_filter1, ...], [arg2_filter1, ...], ...}

See more examples and explanation of this at the [Search Examples](https://github.com/Frozen-Olaf/GAP-Library-Browser/wiki/Search-Examples) page.

***

### Empty Argument Symbol: `\void`
To search for methods that take no arguments, there are two ways:
  1. When searching filter, enter as in the search input:
> \void
  2. When searching method, with `~` optional, enter
> (~)method_name{\void}