To fix the search on this theme I removed display: none; from the 

`    .search .autocomplete {} `
section in the style.min.css

and removed the accidental double quotation mark from 
`'<a href={{link}}">{{title}}</a>' `
to be 
`'<a href={{link}}>{{title}}</a>'` 

in the app.min.js. You can see the working preview at wikiplays.org. Great theme! 