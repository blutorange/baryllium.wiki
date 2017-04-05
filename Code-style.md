Let us not overdo it.

Mainly NetBeans default. You can format code in NetBeans by highlighting the code and pressing `Alt+Shift+F`. You can also set up CodeSniffer, Code Standards Fixer (`psr2/default`) and Mess Detector within NetBeans. Abide by these standards.

Some general remarks and guidelines, though, follow.

# PHP

* Language: Just use English for Mary's sake. This is the de-facto standard and makes this project more accessible for everybody. As an exeption, phpDocs may be written in German when you feel very uncomfortable with English and unable to express more complicated facts. Somebody else should translate them, though.
* Naming conventions: Instance variables, local variables and function names `lowerCamelCase`, class/type names and namespaces `UpperCamelCase`, and static class variables `ALL_CAPS`.
* No hard column limit (number of characters in a line), but try and be sensible and aim for about at most 80 chars/line.
* Aim for one action per statement, use some intermediate variables and don't build a monster statement. Chaining with builders or other classes is ok, but use multiple lines.
* Put instance variables at the top of a class, followed by an optional constructor, followed by instance methods, followed by static functions.
* Don't comment individual lines, but comment (a) methods, (b) classes, and (c) hard-to-understand code blocks/algorithms.
* Do not nest needlessly, and do not make functions too long (more than 20-40 lines). Refactor often, but think about whether it makes sense.
* That should go without saying, but always add the modifiers private/protected/public. Prefer private when possible.
* Prefer `foreach` over `for` when possible. Less mistakes, fun to write and read, and most importantly more idiomatic.
* Put a `use` statement at the beginning of the file and use only the simple name of the class, when possible. Of course, this is not possible when you need two different classes with the same name.
* At least one empty line between functions.
* Indendation is either a tab or exactly 4 spaces. We can reformat with out favourite IDE anyways. When you use tabs, set the tab width to 4 spaces.
* Prefer `'` quoted strings over `"` quoted strings.

# CSS / LESS

## Mixins

Use LESS mixins for more than 2 properties: 

```less
    .mixin-border {
    border-style: solid;
    border-width: 1px;
    border-bottom-width: 4px;
    } 

    .your-class {
     padding...
    color...
    .mixin-border;
    }
```
Mixins are defined in `resources/less-import/moose-mixins.less`.

## Variables

Use LESS variables for colors and sizes:

```less
    @blue: #0080ff;
    @lightgrey: #e4e4e4; 
    @grey: #cacaca;
    @darkgrey: #949494;

    body {
        color: @blue;
    }
```

Mixins are be defined in `resources/less-import/moose-variables.less`.

## Nesting

Use reasonable nesting: 

```less
    .commentlist {
    .comment {
        .comment-date {
            .comment-time {
                color: #888;
            }
        }
    }
    }
```

## Naming

* Classes should be named hypen-style, eg. `your-class` or `moose-great-styling`.
* ID should use underscores, eg. `your_id`, `great_form`.