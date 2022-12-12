# Markdown Cheat Sheet

## Headers

# Header1
## Header2
### Header3
#### Header4
##### Header5

## Emphasis

Italic letters, with *Single Asterisks* or _Single Underscores_.  
Bold letters with **Double Asterisks** or __Double Underscores__.  
Strikethrough with ~~Double Tildes~~.

## Line Breaks

At the end of first line put 2 spaces.    
And the next line.

## Horizontal Rule

Use *** or ---

## Escape Character

is the escape character for markdown    
\*This Text is not Italic due to escape character\*

## Comment

Html comment style work with markdown too.
<!-- This is a comment -->

## Inner Code Block

Inline `code` has `back-ticks around` it.

## Numbered Lists

1. First order
2. Second order
3. Third order

## Bulleted Lists

With - Text  
- First order  
- Second order  
- Third order  

Or with \* Text  
* First order  
* Second order  
* Third order  

## Task list

To create a task list start line with - [ ] and add text for task. To check the task replace the space between the bracket with "x".  
- [x] First Task  
- [ ] Second Task  
- [x] Third Task  

## Links

Link with text: [Open Google](https://www.google.com)

## Tables

| Heading 1 | Heading 2 | Heading 3 |
|---|---|---|
| col1 | col2 | col3 |
| col1 | col2 | col3 |

## Images

From local - Good practice to keep all your images in one folder for each Markdown project. (Normally ./Docs folder create to put images)  
!\[](./Docs/ResourceFolder.png)  
![](./Docs/ResourceFolder.png)   
From Web - Right click on the image in web and select "Copy Image Address, then past it" (Markdown support .gif as well)
![](http://www.google.com/logos/doodles/2015/googles-new-logo-5078286822539264.3-hp2x.gif)


## Language Code Blocks

```c#
string s = "C# syntax";
Console.WriteLine(s);
```

```c++
string s = "C++ syntax";
cout << s << endl;
```

```javascript
var s = "JavaScript syntax";
alert(s);
```
 
```python
s = "Python syntax"
print s
```

```
No language indicated, so no syntax highlighting. 
But let's throw in a tag.
```