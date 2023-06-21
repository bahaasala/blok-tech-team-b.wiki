# Performance

## Sass minify
https://gulpjs.com/

## JS minify
Minifying your JS code removes all unnecessary characters, indentation, comments & long names for variables by replacing it with something shorter. You shorten your code to make the files a smaller size. A smaller file size means a faster load speed for your site. And users often choose the faster website.

![Scherm­afbeelding 2023-06-10 om 13 57 29](https://github.com/bahaasala/blok-tech-team-b/assets/118165939/a180d6df-e899-4ef7-b740-3049a105a4e4)

The code that should be minified is the code that is loaded on the browser, not the source. Because minified code is VERY hard to read and change/improve. Incidentally, this also makes it harder for other online people to copy or steal. So the code we minify is the code we upload to the app version we ultimately upload to the deployment service.

Though it is also possible to automate the minify process. With NPM downloadable software such as uglify-js or minify, but according to digitalocean.com, Terser is the most populair one, because it is able to minify ES5 and ES6. At first we wanted to keep this part of the performance optimization easy. So we decided to us an online tool where you simply paste your JS code into the site form and receive the minified version of it. The site we used is [toptal.com](https://www.toptal.com/developers/javascript-minifier), due to it's simplicity. 

But after doing some more research about gulp and whats possible with that technology. So we wanted to implement a Gulp extension called gulp-minify. This extension works much like gulp-uglify. And does the same thing what toptotals website does. Much like the gulp-uglify we also need a separate folder for the minifier to compress to.

Install the extension and add to dependancies:
```
npm install --save-dev gulp-minify
```

> References:
>
> - JavaScript Minify Tool  | DigitalOcean. (z.d.). https://www.digitalocean.com/community/tools/minify
> - JavaScript Minifier & Compressor | Toptal®. (z.d.). https://www.toptal.com/developers/javascript-minifier

## IMG lazy load alles
binnen de code zelf lazy load

## Compression NPM
https://www.npmjs.com/package/compression

## Task runner
https://gulpjs.com/