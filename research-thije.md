# Bundlers

![webpack-rollup](https://github.com/JopMolenaar/Blok-Tech4-Team-2/assets/90254525/5d6728ea-65b0-4a3b-9f12-a2d9c3ad0c91)


## What do bundlers do?

"A bundler is a development tool that combines many JavaScript code files into a single one that is production-ready loadable in the browser." (Gardón, 2022) 

## How do bundler modules work?

The first thing a module bundler does is generate a relationship map of all the served files. This process is called **Dependency Resolution**. What this does is start at the entry file which should be your main file. It then takes a look at the file to understand it's dependencies. After that it bundles all the parts of code that are needed to work and builds an **Dependency Graph**. The Dependency Graph can then be packed or converted into a single file which the browser can read. 

![webpack-how-it-works](https://github.com/JopMolenaar/Blok-Tech4-Team-2/assets/90254525/0dcdc3ac-5646-462a-83b0-d06f98d83844)



-----
## Which bundler to use?

There are a lot of module bundlers out there in the example below you can see the downloads of the 5 most popular ones.

![which-bundler](https://github.com/JopMolenaar/Blok-Tech4-Team-2/assets/90254525/de08e67e-5d3d-46d8-ae8b-3750868e48ce)


As you can see webpack is by far the most popular one but is it also the best one?

-------------------------------------------------------------------------------------------

### Webpack

#### Pros

- **Multi resource support**, WWebpack has a rich Plugin ecosystem it relies on to bundle other files like CSS and Images.
- **Asset optimization**, Webpack has a lot of highly customizable optimization features. Which result in even faster loading times. Therefore Webpack is the most popular JS bundler. 

#### Cons 

- **Complex** Webpack has a complex and steep learning curve
- **Buggy and slow** Because of all the available plugins can sometimes cause Webpack to be overengineerd. Relying on plugins can cause the bundler to slow.

----------------------------------------------------------------

### Browserify 

#### Pros

- **Simplicity** Browserify provides straightforward npm integrations that allow you to re-use your node code without needing a native CLI.

- **Developers productivity** Browserify allows you to take advantage of the rich npm ecosystem therefore it is easy to learn. 

#### Cons

- **No multi-resource support** Browserify doesn't support multi asset support.

- **Lack of advanced management features** Browserify is limited to the npm ecosystem therefore it lacks powerful asset management tools that can assist you in optimizing your modules.

-------------------------------------------------------------------------------------------

### Rollup

#### Pros 

- **Asset optimization**  Rollup provides rich asset management features allowing you to code-split your bundles for faster browser loads. 

#### Cons

- **Budding developer ecosystem** Rollup  is ideal quick tasks but when creating larger apps the lack of plugins might become a problem.

-------------------------------------------------------------------------------------------

### Fusebox

#### Pros 

- **Excellent developer experience** Fusebox has minimum default styles therefore it is easy to learn.

- **CSS** The css in fusebox will automatically be split and optimized.

-------------------------------------------------------------------------------------------
## Gulp

Is actually one of the more older bundlers and would not be used in todays applications but since my team picked to bundle the css, I will install it to compress your js files. Here is how:

First we have to install GULP 

``` terminal
    nmp i gulp
 ```

``` terminal
    nmp i -D gulp-uglify
 ```

 Create a gulpfile.js file and paste the following code.

 ``` javascript
    const gulp = require("gulp")
    const minifyjs = require("gulp-uglify")
    const livereload = require("gulp-livereload")

    // Bundle the js
    gulp.task("bundleJS", function () {
    return gulp
    .src("./static/js/*.js")
    .pipe(bundleJS())
    .pipe(gulp.dest("./static/js/"))
    .pipe(livereload())
})
    gulp.task("watch", function () {
        livereload.listen() // Start livereload
        gulp.watch("./static/styles/*.scss", gulp.series("sass", "bundleJS"))
})

    // Default Task
    gulp.task("default", gulp.parallel("watch", "sass", "bundleJS"))
 ```




#### Resources:

- [Using Browserify](https://www.youtube.com/watch?v=CTAa8IcQh1U&t=13s)
- [Image 1](https://dev.to/alexmercedcoder/the-wonderful-world-of-javascript-bundlers-3ek6)
- [Image 2](https://www.cleveroad.com/blog/gulp-browserify-webpack-grunt/)
- [Image 3](https://snipcart.com/blog/javascript-module-bundler)
- [Infomartion about bundlers](https://snipcart.com/blog/javascript-module-bundler)
- [GULP](https://gulpjs.com/)
- [GULP JS bundler](https://www.youtube.com/watch?v=xgPlMPVWD7U)







