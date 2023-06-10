# Sass

What does Sass do? Sass is a preprocessor for stylesheets. Which means you can divide complex and hard to maintain css stylesheets into smaller sheets. That makes working with large teams much easier because you don't have to scroll through a huge CSS file. In our app for instance, we divided the entire layout, typography and colors in separate sheets. This way way we keep everything organized and easy to look up. And when these files are used in the browser, sass compiles these separate files into one CSS with a server command. We also put this command into our package.json script. This way, every time we start the server, it uses this command to compile all SASS into CSS. That looks like this:

```
"watch": "npx sass --watch scss/index.scss:public/styles/index.css"
```

SASS has two syntaxes, the commonly used .scss, and .sass. With the first one, .scss, all valid CSS is also valid in SCSS. And for .sass, that one uses indentation. Which means no curly braces to nest statements, and newlines instead of semicolons. We decided to use SCSS because we were a little bit more familiar with the CSS-like structure.

## Variables
Even though CSS has it's own variables, we decided to use SASS's variables because we wanted to try out a few easy to implement features that SASS has to offer. Because of the short deadline we decided to keep it simple. That said, we mainly used SASS variables for colors. That looks like this:

``` scss
$color-white: #ffffff;
$color-black: #000000;
$color-grey: #909090;
$color-blue: #1B2739;
$color-blue--lighter: #4CA6FE;
$color-orange: #E85C05;
$color-red: #e80505;
```

## Nesting
Nesting in SASS is much like nesting in HTML. This helps to keep large lines of styling readable in a blink of an eye. So we tried to apply that to our own styling as properly as possible. That looks like this:

``` scss
.home{
    &__intro-container{
        margin: 35px 25px 0px 25px;
        .logo{
            width: 200px;
        }
        .tagline{
            font-size: 20px;
            font-weight: 100;
            color: $color-blue;
            margin-bottom: 10px;
            margin-top: 40px;
        }
        .title{
            max-width: 300px;
        }
        .btn{
            margin-top: 35px;
            margin-left: 120px;
        }
    }
    &__trips-container{
        position: relative;
        margin-top: 50px;
    }
}
```

## Partials
Much like a templating engine. We can make partials out SASS files. You start your partial with an underscore. For instance, something like _partial.scss. We did divide the files, but we didn't use any partials. Because we didn't find it useful to implement and it would complicate the structure.

## Modules
With @use you can load in other SASS files as a module. That way you can refer to variables, mixins and functions. Instead of using @use, we simply let the SASS compiler, compile the files and give us the desired styling results. To keep it simple.

## Mixins
With mixins you can make groups of CSS declarations that you can use site wide. This keeps your code as short as possible. We didn't find a use for this feature in our app.

## Extend/Inheritance
Will make you be able to share a set of CSS properties with multiple selectors. This was a confusing feature of SASS to us. Considering the current complexity of our app, we didn't use this SCSS feature.

## Operators
Lets you do simple math with math operators like: +, -, *, math.div & %. This is for advanced styling. Obviously we didn't implement this into our own code. But it is good to know that advanced features like this exist?

> References:
>
> - Sass: Sass Basics. (z.d.). https://sass-lang.com/guide

