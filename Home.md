# Welcome to the GAP-Library-Browser wiki!
## Here I will explain some 'hidden' functionalities of the GAP Library Browser, and how to use them :).
## These functionalities are:
  * Search input suggestions
  * Open a file from the browser
  * Sorting the table from a search result
  * Filter the table from a search result to focus on certain content
    - Hide trivial GAP methods
  * View full text for (very) long text content

***
### Search input suggestions
This browser supports search suggestions based on your input so that you don't need to type in long names from GAP! The search input suggestions list is scrollable, and the first five items (at most) on the list are from your search histories, if there was any.

You can use either keyboard or mouse cursor to navigate through the suggestions and to confirm one suggestion by a mouse click or pressing the `Enter` key. You can press the `Esc` key to close the suggestions!

<img width="800" alt="Screenshot 2022-12-28 at 23 55 23" src="https://user-images.githubusercontent.com/114816107/209886488-4a7c4900-7298-4cef-abe2-ed4f4821d46f.png">

***
### Open a file from the browser
<img width="1024" alt="Screenshot 2022-12-26 at 12 02 52" src="https://user-images.githubusercontent.com/114816107/209546824-363fac43-f1fe-4b1b-957e-dc32c2c8ba6d.png">
Here in the search result page for searching the GAP operation **_Order_**, in the table column 'File Path', the path of the file in which the GAP method is installed is displayed.

* While pressing `Shift`, mouse-clicking the content, the browser will open the directory where the file resides in your file system, with the file being highlighted.
* While pressing `Ctrl`, mouse-clicking the content, the browser will open the file directly.

#### Note:
For opening the file directly, if in your OS the text editor is not previously specified for GAP file with extensions `.g`, `.gi` or `.gd`, then the following error message will show up:
<img width="848" alt="Screenshot 2022-12-26 at 12 27 28" src="https://user-images.githubusercontent.com/114816107/209548991-4c654dfc-4548-4105-ba72-e57f9d4cf5b4.png">

To solve this issue, one option is to open the directory of the file by clicking the file path while pressing `Shift`, then from there open the file manually and specify the default text editor for it. Now if you use the browser to open the same kind of files, the browser will open the file via the text editor that you specified!

#### Note:
In the table, many file paths are of canonical form: `./path/to/file`. In such cases, `.` represents the root path of the GAP system in your computer. For file paths not of this form, it means that the files behind these paths reside elsewhere from the GAP system, however, this will not affect opening the file from the browser. The GAP root path can be checked in a running GAP session via the command: 

`GAPInfo.RootPaths;` the last element of the output is the GAP root path.

or simply, 
`GAPInfo.RootPaths[3];`

***
### Sorting the table
You can sort the table by clicking column header, the upper or lower triangle on the column header represents if the table is in ascending or descending natural order respectively. The images are examples of sorting the table of the GAP operation **_Order_** by method rank value.
<img width="998" alt="Screenshot 2022-12-26 at 17 10 38" src="https://user-images.githubusercontent.com/114816107/209570583-9f78cdf9-9383-4335-8398-de3bad9db118.png">
<img width="998" alt="Screenshot 2022-12-26 at 17 10 22" src="https://user-images.githubusercontent.com/114816107/209570585-8666515b-3596-499b-b346-35fd5d66f3b8.png">

***
### Filter the table
You can filter the table by putting text pattern into the 'Table filtering' box to filter out all the un-matching methods in the table, keeping the matching ones. This filtering is applied to all the content of the table, in other words, you can filter by method name, method argument, rank value, source code file path, and the line number range in the source code file.

You can click the 'Hide Trivials' checkbox to filter out all less interesting methods:
  - system getters/setters
  - system mutable setters
  - default methods that do nothing, derived automatically from method installation.

Below is an example of filtering the table derived from searching the GAP operation **_Order_** to get entries containing matrix.
<img width="912" alt="Screenshot 2022-12-26 at 19 38 32" src="https://user-images.githubusercontent.com/114816107/209578987-28c5c8d7-3c9a-4a35-a6e2-2848fed1578c.png">

***
### View full text for very long text content
For very long texts, view them using the resizable and scrollable full text displayer at the bottom of any search result page. Simply click on an entry of your interest in the table, the full content of it will be displayed at the bottom!

Note: The full text displayer adapts to the size of the window of the browser. So in any case of resizing the window, the displayer will adjust the text displayed so that its area is filled.

<img width="912" alt="Screenshot 2022-12-28 at 23 37 46" src="https://user-images.githubusercontent.com/114816107/209885132-1ba79543-edd4-4219-a9cc-103a5c58b7f2.png">

An alternative way for viewing less longer content, is to hover your cursor over the entry of your interest in the table for a 'tip' full text 
to be displayed. However, note that this is not ideal for a very long text, as the tip could go beyond your screen display!

<img width="800" alt="Screenshot 2022-12-28 at 23 49 34" src="https://user-images.githubusercontent.com/114816107/209886171-e4f9bdee-db00-4296-8d60-241836968b6a.png">

\
Another potentially helpful way is to expand a column in a table by dragging your cursor on the boundaries of the column header!

<img width="800" alt="Screenshot 2022-12-31 at 01 22 36" src="https://user-images.githubusercontent.com/114816107/210120994-ae929c72-412f-43c3-a80d-e8e282c370cf.png">


