
## Search Method (type 1)

When searching
> method_name{[arg1_filter1, arg1_filter2], [arg2_filter1, arg2_filter2], ...}

the browser will return the methods that match the name pattern, take at least two arguments, and the first two arguments can apply the exact filters as specified.

<br/>

When searching
> method_name{[arg1_filter1, ...], [arg2_filter1, ...]}

the browser will return the methods that match the name pattern, take exactly two arguments, and each of these two arguments applies to a superset of the filters as specified in the corresponding location.

<br/>

To specify only the filters of the second argument of the method, and ignore the first argument and the third argument, one can do
> method_name{[...], [arg2_filter1, arg2_filter2, arg2_filter3, ...], [...]}

the browser will return the methods that match the name pattern, take exactly three arguments, and the second argument applies to a superset of the filters as specified by the user.

<br/>

To specify only the filters of the method to search, and ignore the method name, one can do
> ...{filter1, filter2, filter3, ...}

This is similar to searching Filter (type 3), but in the case of searching Method (type 1), the user can specify the requirement for the method arguments in more details (e.g., argument number, argument order, etc.)! Take the following as an example:
> ...{[arg1_filter1, ...], [arg2_filter1, ...], ...}
