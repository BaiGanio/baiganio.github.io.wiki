
Working with unit tests could be boring, but not when you set up yourself the right way ;)

We encourage you to examine our [karma.config.js](https://github.com/BaiGanio/baiganio.github.io/blob/master/karma.conf.js)
- use it as base template for your projects
- adjust it to your own preferences
---
Pay attention to these two lines from `scripts` sections in [packaje.json](https://github.com/BaiGanio/baiganio.github.io/blob/master/package.json)
- `"test:coverage": "ng test --code-coverage"`
- `"test:headless":"ng test --watch=false --browsers=ChromeHeadless --code-coverage"` 

We use them to running the tests and measure code coverage.
- first line can be executed as the following command `npm run test:coverage` 
  - it opens the configured browser automatically
---
To speed up local testing, you can target a specific test file:
- `ng test --include='**/my-service.service.spec.ts' --code-coverage`
- `ng test --include='**/my-component.component.spec.ts' --code-coverage`