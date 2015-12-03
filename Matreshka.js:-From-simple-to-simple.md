Hi there! In this article I’ll tell you how to use [Matreshka](http://matreshka.io/) with the help of three simple examples. We’ll explore basic features of Matreshka, get to know how to work with data and study collections.

Let me remind you that Matreshka is a front-end framework which complies with the principles, such as
- No logic in HTML
- Entity minimum
- Arbitrary architecture

Matreshka implements a simple two-way data binding syntax and makes active use of [accessors](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty) (getters and setters).

```js
this.bindNode("x", "input.my-node");
this.on("change:x", function() {
  alert(this.x);
});
this.x = "Wow!";
```


A programmer has access to data like to ordinary object properties, and collections independently generate HTML tree while adding, deleting and sorting elements. Having specified a few rules [described in the documentation](http://matreshka.io), you don’t need to pay attention to the view state — you just work with data only.

## 1. Hello World!
Let’s start with something very simple: add necessary scripts to the page and bind ``x`` property to two nodes on the page: text field (two-way binding) and ordinary ``<div>`` (one-way binding). Output the message to the console on property changing.

First, let’s create an HTML file.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>My first application on the base of Matreshka</title>
    </head>
    <body>
        <input type="text" class="my-input">
        <div class="my-output"></div>
        <script src="http://cdn.jsdelivr.net/matreshka/latest/matreshka.min.js"></script>
        <script src="js/app.js"></script>
    </body>
</html>
```

Now let’s create a JS file — *js/app.js* with the following content:

```js
var Application = Class({
    'extends': Matreshka,
    constructor: function() {

        // bind x property to the text field
        this.bindNode( 'x', '.my-input' );

        // bind x property and block to my-output class
        this.bindNode( 'x', '.my-output', {
            setValue: function( v ) {
                this.innerHTML = v;
            }
        });

        // if х property has been changed, display it in the console
        this.on( 'change:x', function() {
            console.log( 'x has been changed to' + this.x );
        });
    }
});

var app = new Application();
```

Now open the console and enter:

```js
app.x = "Wow!";
```

As you may notice, three things have happened:
1. The input field value has been updated
1. The content of HTML block has been updated
1. The information about ``x`` being changed, has been displayed in the console

On the text entering the text field:
1. ``x`` property has been updated
1. The content of HTML block has been updated
1. The information about ``x`` being changed, has been displayed in the console

As you see, it isn’t necessary to catch the input event in the text field manually; you don’t have to set values to HTML nodes manually on property being changed; you don’t need to announce a descriptor yourself.

Remember, it even works in Internet Explorer 8.

2. The form of authorization. Get acquainted with the «model» ([Matreshka.Object](http://matreshka.io/#!Matreshka.Object))

The following example is the implementation of the authorization form on the site. We have got two text fields: login and password. There are two checkboxes: «show password» and «remember me». There’s one button: «sign in». Let’s say that the validation of the form is completed when the login length is not less than 4 characters and the password one — 5 characters.

![](https://cdn-images-1.medium.com/max/800/0*4me39BM5UCgTPJL5.)

A little theory: [Matreshka.Object](http://matreshka.io/#!Matreshka.Object) plays the role of the class which creates objects of a key-value type. In each class instance the properties which are responsible for the data (the ones that will be passed to the server, for example) can be separated from other properties (the ones that the server doesn’t need but define the application behaviour). In this case, login, password and “remember me” are the data which we send to the server, but the property that defines if the form is valid is not passed.

You can find more detailed and actual information about this class in [the documentation](http://ru.matreshka.io/#Matreshka.Object).

