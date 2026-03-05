#mustache.js - Logic-less {{mustache}} templates with JavaScript

## JavaScript's dot notation may be used to access keys that are properties of objects in a view.
View:
``` 
{
  "name": {"first": "Michael","last": "Jackson"},
  "age": "RIP"
}
```
Template:
``` 
* {{name.first}} {{name.last}}
* {{age}}
```
Output:
``` 
* Michael Jackson
* RIP
```

## Non-Empty Lists
If the person key exists and is not null, undefined, or false, and is not an empty list the block will be rendered one or more times.
When the value is a list, the block is rendered once for each item in the list. The context of the block is set to the current item in the list for each iteration. In this way we can loop over collections.
View:
``` 
{
  "stooges": [{ "name": "Moe" },{ "name": "Larry" },{ "name": "Curly" }]
}
```
Template:
``` 
{{#stooges}}<b>{{name}}</b>{{/stooges}}
```
Output:
``` 
<b>Moe</b><b>Larry</b><b>Curly</b>
```

## When looping over an array of strings, a . can be used to refer to the current item in the list.
View:
``` 
{"musketeers": ["Athos", "Aramis"]}
```
Template:
``` 
{{#musketeers}}
* {{.}}
{{/musketeers}}
```
Output:
``` 
* Athos
* Aramis
```

## If the value of a section variable is a function, it will be called in the context of the current item in the list on each iteration.
View:
``` 
{
  "beatles": [
    { "firstName": "John", "lastName": "Lennon" },{ "firstName": "Paul", "lastName": "McCartney" },
  ],
  "name": function () {return this.firstName + " " + this.lastName;}
}
```
Template:
``` 
{{#beatles}}
* {{name}}
{{/beatles}}
```
Output:
``` 
* John Lennon
* Paul McCartney
```

## Inverted Sections
An inverted section opens with {{^section}} instead of {{#section}}. The block of an inverted section is rendered only if the value of that section's tag is null, undefined, false, falsy or an empty list.
View:
``` 
{"repos": []}
```
Template:
``` 
{{#repos}}<b>{{name}}</b>{{/repos}}
{{^repos}}No repos :({{/repos}}
```
Output:
``` 
No repos :(
```

## Functions
If the value of a section key is a function, it is called with the section's literal block of text, un-rendered, as its first argument. The second argument is a special rendering function that uses the current view as its view argument. It is called in the context of the current view object.
View:
``` 
{
  "name": "Tater",
  "bold": function () {
    return function (text, render) {
      return "<b>" + render(text) + "</b>";
    }
  }
}
```
Template:
``` 
{{#bold}}Hi {{name}}.{{/bold}}
```
Output:
``` 
<b>Hi Tater.</b>
```

## Partials
Partials begin with a greater than sign, like {{> box}}.
Partials are rendered at runtime (as opposed to compile time), so recursive partials are possible. Just avoid infinite loops.
They also inherit the calling context. Whereas in ERB you may have this:
``` 
<%= partial :next_more, :start => start, :size => size %>
```
Mustache requires only this:
``` 
{{> next_more}}
```
Why? Because the next_more.mustache file will inherit the size and start variables from the calling context. In this way you may want to think of partials as includes, imports, template expansion, nested templates, or subtemplates, even though those aren't literally the case here.
For example, this template and partial:
``` 
base.mustache:
<h2>Names</h2>
{{#names}}
  {{> user}}
{{/names}}

user.mustache:
<strong>{{name}}</strong>
```
Can be thought of as a single, expanded template:
``` 
<h2>Names</h2>
{{#names}}
  <strong>{{name}}</strong>
{{/names}}
```
In mustache.js an object of partials may be passed as the third argument to Mustache.render. The object should be keyed by the name of the partial, and its value should be the partial text.
``` 
Mustache.render(template, view, {
  user: userTemplate
});
```


