To build an app with Angular, jQuery and JavaScript, tested with karma and Protractor.

###Steps
1. `mkdir <projectname>` yes
1. `bower init`
2. `bower install jquery --save`          yes
3. `bower install bootstrap --save`       yes
4. `bower install angular --save`         yes
5. `bower install angular-resource —save` yes
6. `bower install angular-mocks --save-dev` yes
7. `bower install angular-route --save-dev` yes
8. `npm init`                               yes
9. `npm install karma --save-dev`           yes
10. `npm install karma-jasmine karma-chrome-launcher karma-phantomjs-launcher --save-dev` yes
12. `npm install -g karma-cli`              yes
13. `touch .gitignore`                      yes
```
bower_components
node_modules
```
*  don’t put secrets.yml in .gitignore
12. `touch test/karma.conf.js`
[file to copy](https://github.com/timoxman/-General-Stuff/blob/master/karma.conf.js) yes

13. `npm install -g protractor`
14. `webdriver-manager update`
15. `npm install --save-dev protractor`
install protractor ..? check with protractor --version
16. `npm start`
17. `npm test`
18. 
java -version - get java version, load from here:
download java kit
http://www.oracle.com/technetwork/java/javase/downloads/index.html

19. `npm install --save http-server`
20. `npm install http-server -g`
21. `http-server` -starts a server
22. `webdriver-manager start` (on new window - starts another server)
look on port : http://localhost:8080/ (view server here)

touch e2e/conf.js
```js
exports.config = {
 seleniumAddress: 'http://localhost:4444/wd/hub',
 specs: ['todo-spec.js']
};
```

touch e2e/featureTest_feature_spec.js - create feature test
protractor test/e2e/conf.js - run protractor

http-server - start server