# Performance

## Sass minify
https://gulpjs.com/

## JS minify
Minifying your JS code removes all unnecessary characters, indentation, comments & long names for variables by replacing it with something shorter. You shorten your code to make the files a smaller size. A smaller file size means a faster load speed for your site. And users often choose the faster website.

The code that should be minified is the code that is loaded on the browser, not the source. Because minified code is VERY hard to read and change/improve. Incidentally, this also makes it harder for other online people to copy or steal. So the code we minify is the code we upload to the app version we ultimately upload to the deployment service.

Though it is also possible to automate the minify process. With NPM downloadable software such as uglify-js or minify, but according to digitalocean.com, Terser is the most populair one, because it is able to minify ES5 and ES6. But we wanted to keep this part of the performance optimization easy. So we decided to us an online tool where you simply paste your JS code into the site form and receive the minified version of it. The site we used is [toptal.com](https://www.toptal.com/developers/javascript-minifier), due to it's simplicity. 

https://www.digitalocean.com/community/tools/minify
https://www.toptal.com/developers/javascript-minifier

## IMG lazy load alles
binnen de code zelf lazy load

## Compression NPM
https://www.npmjs.com/package/compression

## Task runner
https://gulpjs.com/