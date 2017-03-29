## Colors

* main color: blue #0080ff; 
* light grey #e4e4e4;
* grey #cacaca;
* dark grey #949494; 

Font:  Overpass 
https://fonts.googleapis.com/css?family=Overpass

Use less mixins for more than 2 properties, example: 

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

Use less variables for colors or sizes. 

Use reasonable nesting: 

    .commentlist {
    .comment {
        .comment-date {
            .comment-time {
                color: #888;
            }
        }
    }
    }

class name: .your-class (hyphen)

ID name: #your_id (underscore)