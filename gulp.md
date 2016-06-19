# Using with Gulp

## Add gulp tasks

```javascript
gulp.task('updateLambda', ['zip'], function(done) {
  aglex.updateLambda('dist/lambda.zip').then(done);
  return;
});

gulp.task('addLambdaPermission', function(done) {
  aglex.addLambdaPermission().then(done);
  return;
});

gulp.task('updateApi', function(done) {
  aglex.updateApi().then(done);
  return;
});

gulp.task('deployApi', function(done) {
  if (!argv.stage) {
    console.log('Please use --stage STAGENAME');
    return;
  }
  aglex.deployApi(argv.desc, argv.stage, argv.stagedesc).then(done);
  return;
});

gulp.task('listStages', function(done) {
  aglex.getApiStages().then(function(data) {
    console.log(data);
    done();
  });
  return;
});
```

## example task: generate lambda zip

Install npm packages under dist folder, and zip all contents.

```javascript
gulp.task('copyPackages', function() {
  var install = require('gulp-install');

  return gulp.src('./package.json')
    .pipe(gulp.dest('build'))
    .pipe(install({production: true}));
});

gulp.task('zip', ['copyPackages'], function() {
  var zip = require('gulp-zip');

  return gulp.src(['build/**', '!build/package.json'])
    .pipe(zip('lambda.zip'))
    .pipe(gulp.dest('dist'));
});
```
