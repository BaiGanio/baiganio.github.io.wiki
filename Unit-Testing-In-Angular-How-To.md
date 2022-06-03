
Working with unit tests could be boring, but not when you set up yourself the right way ;)
- The [karma.config.js](https://github.com/BaiGanio/baiganio.github.io/blob/master/karma.conf.js){:target="_blank"} is configured by our team preferences. 
  - we encourage you to examine the file 
  - use it as base template for your projects
  - adjust it by your own preferences
- Writing custom commands for executing the tests and measuring code coverage could be done from the `scripts` sections in the [`packaje.json`](https://github.com/BaiGanio/baiganio.github.io/blob/master/package.json){:target="_blank"} file. Examine the following lines:
  - `"test:coverage": "ng test --code-coverage"`
  - `"test:headless":"ng test --watch=false --browsers=ChromeHeadless --code-coverage"` 

- To speed up local testing, you can target a specific test file:
  - `ng test --include='**/my-service.service.spec.ts' --code-coverage`
  - `ng test --include='**/my-component.component.spec.ts' --code-coverage`