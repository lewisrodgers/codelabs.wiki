This is a collection of resources accumulated over past few years of frontend development of things we've used regularly or would like to add to the stack.

# Front End

[Article: Frontend frameworks showdown: Angular vs. React vs. Vue](https://clockwise.software/blog/angular-vs-react-vs-vue/)  
[Angular](https://angular.io/)  
[React](https://reactjs.org/)  

## UI frameworks

[Angular Material](https://material.angular.io/) - Material Design components for Angular  
[Materializecss](http://materializecss.com/)
[Material-UI](https://github.com/mui-org/material-ui) - React components that implement Google's Material Design
[Bootstrap](https://getbootstrap.com/)

## Useful JS libraries

[Moment.js](https://momentjs.com/) - Validate, manipulate, and display dates and times in JavaScript  
[Datajs](http://www.datejs.com/) - Comprehensive, yet simple, stealthy and fast    
[Format.js](https://formatjs.io/) - Internationalize your web apps on the client & server  
[Globalize.js](https://github.com/globalizejs/globalize) - Internationalization and localization that leverages the official Unicode CLDR JSON data

## Code quality

[Can We Code Without Comments?](https://medium.com/appsflyer/can-we-code-without-comments-maybe-2075abfc2ace) - The importance of logging, unit testing, and separation of concerns (or single purpose functions).

### Style guides
[Standard JS](https://standardjs.com/)  
[Google JavaScript style guide](https://google.github.io/styleguide/jsguide.html)  
[Airbnb style guide](https://github.com/airbnb/javascript)  
[Angular style guide](https://angular.io/guide/styleguide)

### Enforce styles
Linting ([jslint vs jshint vs eslint](https://stackoverflow.com/questions/6803305/should-i-use-jslint-or-jshint-javascript-validation)) - Lint in the editor (feedback while coding), or during local build process (use relaxed rules so the build system succeeds during development). If you’re adhering to one of the above style guides consider enabling the plugin for the linting service you’re using.

[lint-staged](https://github.com/okonet/lint-staged) - Linting makes more sense when running before committing your code. By doing that you can ensure no errors are going into repository and enforce code style. But running a lint process on a whole project is slow and linting results can be irrelevant. Ultimately you only want to lint files that will be committed.

## Testing

[Write tests. Not too many. Mostly integration.](https://blog.kentcdodds.com/write-tests-not-too-many-mostly-integration-5e8c7fff591c)  
[Reddit: Testing before Git push vs after](https://www.reddit.com/r/devops/comments/4kvi79/testing_before_git_push_vs_after/)  
[Article: Angular Testing: A Developer’s Introduction — SitePoint](https://www.sitepoint.com/angular-testing-introduction/)  
[Karma](https://karma-runner.github.io)  
[Jasmine](https://jasmine.github.io/) (unit tests)  
[Protractor](https://www.protractortest.org/#/) (e2e)  
[Istanbul](https://istanbul.js.org/) (code coverage)  
[gremlins.js](https://github.com/marmelab/gremlins.js/blob/master/README.mdgrem) - simulates random user actions: gremlins click anywhere in the window, enter random data in forms, or move the mouse over elements that don't expect it. Their goal: triggering JavaScript errors, or making the application fail. If gremlins can't break an application, congrats! The application is robust enough to be released to real users.

# Backend

Python  
[Flask](http://flask.pocoo.org/)  
[pipenv](https://docs.pipenv.org/) (package control)

## Code quality

[Pep8](https://www.python.org/dev/peps/pep-0008/)

# DevOps

[Article: A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/)  
[Gitflow workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)  
[Udacity Git Commit Message Style Guide](http://udacity.github.io/git-styleguide/)