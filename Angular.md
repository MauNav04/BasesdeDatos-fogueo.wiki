## Binding

- Binding attributes and methods

- Interpolation: we can have a variable in ts and show it in html {{}}


Componenets are refered to using Selectors

Router is very important, investigate further.

## Directives

Directive is like a component but without an html or css, it attaches to a host element and changes the behavior of it

*ng if: this is an structural directive. It will show something if its set to true.
*ng for: It iterates over a set of objects:

![image](https://github.com/MauNav04/BasesdeDatos-fogueo/assets/50973343/c03653f5-8afc-4c39-965f-24da199e74d9)


![image](https://github.com/MauNav04/BasesdeDatos-fogueo/assets/50973343/4559c1dc-fe1a-4de1-a158-557f999e70d6)


### Apply a certain CSS class to a HTML rendering

Using *ngFor we can go render an array of data, but we can also access the internal attributes of the items of that array; this means that we can use the typescript-object properties to apply a certain css class in html.

![image](https://github.com/MauNav04/BasesdeDatos-fogueo/assets/50973343/f503c56a-35fc-4a7c-94e7-1b01356eb62d)

### Create custom directives

One can create its own directives by using de cli command 
`ng g d <directive name>`
<br>
<br>
Then we can create a certain function or feature and apply it to HTML as if it was an attribute
We should see something like this after generating the directive:
![image](https://github.com/MauNav04/BasesdeDatos-fogueo/assets/50973343/ac20662e-c9cf-49fd-82eb-2dcc1f652c82)

Now we can use decorators @HostBinding and @HostListener to connect the directive with its host (the html element)

## Pipes

... its hard... investigate further.

## Constructors

In Angular the constructor usually only holds the dependencies. Thats because the property bindings may ot be available until you run 'ngOnInit' which is the first time change detection runs in this component.

So usually on init-lifecycle is were the setup is done and will hold required starting values.

## Change detection

Behind the scenes angular uses 'zone.js' to  manipulate and supervise async activities and re-render html components respectively. We can use 'ngDoCheck' to do few things but is very useful for debugging.

# Smart components vs Dumb components (container vs presentational)

This is like for very complex cases and it helps to rationalize and manage all the internal proceses ... not so sure.