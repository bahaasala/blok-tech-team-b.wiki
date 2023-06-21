# Performance

## Gulp and uglify css

Gulp is a JavaScript task runner and build system that automates repetitive tasks in the development workflow. It simplifies the process of tasks such as file manipulation, code compilation, and asset optimization. By defining tasks in a configuration file, developers can specify the source files, transformations, and destinations for their projects.

But for our project we only use it for uglifying the css. Why would you want to do that? If you uglify your css file, or in other terms format it. You delete all unneeded spaces, comments etc. That makes your file size smaller. So that when the user loads up the website, it loads just a little bit faster. In our project we used a Gulp extension to do that automatically. The gulp-uglify extension needs some setup. But in short it grabs our compiled Sass css file. And the extension uglifies that file and puts it in a separate folder that the website loads.

<img width="1372" alt="Scherm­afbeelding 2023-06-21 om 14 32 09" src="https://github.com/bahaasala/blok-tech-team-b/assets/118165939/157ea09c-ddcb-48c8-8a1c-925f08a3de3b">

Install the extension:
```
npm install --save gulp-uglifycss
```

Set up Gulp and Gulp-uglify
``` javascript
const gulp = require("gulp")
const cleanCSS = require("gulp-clean-css")

function minifyCss() {
  return gulp
    .src("public/css/index.css")
    .pipe(cleanCSS())
    .pipe(gulp.dest("public/css/min"))

}

exports.default = gulp.series(minifyCss)
```

> References:
>
> - gulp.js. (z.d.). https://gulpjs.com/
> - npm: gulp-uglifycss. (z.d.). npm. https://www.npmjs.com/package/gulp-uglifycss
> - How to Minify CSS, JS, and HTML - KeyCDN Support. (z.d.). KeyCDN. https://www.keycdn.com/support/how-to-minify-css-js-and-html

## JS minify
Minifying your JS code removes all unnecessary characters, indentation, comments & long names for variables by replacing it with something shorter. You shorten your code to make the files a smaller size. A smaller file size means a faster load speed for your site. And users often choose the faster website.

![Scherm­afbeelding 2023-06-10 om 13 57 29](https://github.com/bahaasala/blok-tech-team-b/assets/118165939/35bac1d2-be33-4004-98e0-a5194617334d)

The code that should be minified is the code that is loaded on the browser, not the source. Because minified code is VERY hard to read and change/improve. Incidentally, this also makes it harder for other online people to copy or steal. So the code we minify is the code we upload to the app version we ultimately upload to the deployment service.

Though it is also possible to automate the minify process. With NPM downloadable software such as uglify-js or minify, but according to digitalocean.com, Terser is the most populair one, because it is able to minify ES5 and ES6. At first we wanted to keep this part of the performance optimization easy. So we decided to us an online tool where you simply paste your JS code into the site form and receive the minified version of it. The site we used is [toptal.com](https://www.toptal.com/developers/javascript-minifier), due to it's simplicity. 

But after doing some more research about gulp and whats possible with that technology. So we wanted to implement a Gulp extension called gulp-minify. This extension works much like gulp-uglify. And does the same thing what toptotals website does. Much like the gulp-uglify we also need a separate folder for the minifier to compress to.

Install the extension and add to dependancies:
```
npm install --save-dev gulp-minify
```

Setup gulp-minify:
```javascript
const minify = require('gulp-minify');
 
gulp.task('compress', function() {
  gulp.src(['lib/*.js', 'lib/*.mjs'])
    .pipe(minify())
    .pipe(gulp.dest('dist'))
});
```

> References:
>
> - JavaScript Minify Tool  | DigitalOcean. (z.d.). https://www.digitalocean.com/community/tools/minify
> - JavaScript Minifier & Compressor | Toptal®. (z.d.). https://www.toptal.com/developers/javascript-minifier

## IMG lazy load
Our site uses a lot of background and trip images. Those images file sizes can slowly add up, which can make the site load very slow. With IMG lazy load we can bypass that issue without making the files size small for every images that the site uses. With lazy load the image only renders when it is in view of the users screen. But lazy load can also be included added to iframes.

For example:
```html
<img src="image.jpg" alt="..." loading="lazy" />
<iframe src="video-player.html" title="..." loading="lazy"></iframe>
`html
```

We included this feature to... by doing...

> References:
>
> - Lazy loading - Web performance | MDN. (2023, 30 maart). https://developer.mozilla.org/en-US/docs/Web/Performance/Lazy_loading

## Compression 
Compression is an Node.js compression middleware. Which allows to compress image files down that are being sent in. In our project the user is able to upload is his or her own profile picture. Sometimes those files that users send in are very large in file size. To make sure the site keeps running smoothly we want to downsize those files sizes. Currently the user is to send in a profile picture as large as 10MB. That is very large, but the compressor turns that file to approximately 70kb to 50kb. This makes sure our site doesn't slow down because of extremely large images.

A small example used in our app:
```javascript
const compressImage = async (source, destination, quality) => {
  await sharp(source).jpeg({ quality: quality }).toFile(destination)
}
const compressProfilePicture = async (source, destination) => {
  await compressImage(source, destination, 80)
}
```

Het doel van deze code is om een afbeelding te comprimeren met behulp van de sharp-library. De functie compressImage kan worden gebruikt om afbeeldingen te comprimeren met een aangepaste kwaliteit, terwijl de functie compressProfilePicture specifiek is ontworpen om profielfoto's te comprimeren met een vooraf gedefinieerde kwaliteit van 80.
Install the extension and add to dependancies:
```
$ npm install compression
```

> References:
>
> - npm: compression. (z.d.). npm. https://www.npmjs.com/package/compression