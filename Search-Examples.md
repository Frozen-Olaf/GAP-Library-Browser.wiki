For instance, when searching
> method_name{[arg1_filter1, arg1_filter2], [arg2_filter1, arg2_filter2], ...}

it will return all the methods that match the name pattern, at least take two arguments, and at the same time, the first two arguments are of the filters exactly as specified by the user. Methods returned can take more than two arguments as long as the condition is met.

For instance, when searching
> method_name{[arg1_filter1, ...], [arg2_filter1, ...]}

it will return all the methods that match the name pattern, take exactly two arguments, and at the same time, each of these two arguments is of a superset of the filters as specified by the user at that argument position.
   
  3. This also allows user to bypass arguments at certain positions of the method.

For instance, to specify only the filters of the second argument of the method to search, and ignore the first argument and the third argument, one can do
> method_name{[...], [arg2_filter1, arg2_filter2, arg2_filter3, ...], [...], ...}

it will return all the methods that match the name pattern, take at least three arguments, and at the same time, the second argument is of a superset of the filters as specified by the user.

  4. This as well allows user to ignore method name for searching by entering `...` as the method name.

For instance, to specify only the filters of the method to search, and ignore the method name, one can do
> ...{filter1, filter2, filter3, ...}

This is similar to searching by a number of filters, but in this case of searching method, the user can specify the requirement for the arguments in more details (e.g., argument number, argument order, etc.)! Take the following as an example:
> ...{[arg1_filter1, ...], [arg2_filter1, ...], ...}