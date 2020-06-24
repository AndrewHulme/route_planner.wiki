## Code Coverage

Recourse 

https://github.com/cypress-io/code-coverage

Install
```
npm install -D @cypress/code-coverage
```
Add to your cypress/support/index.js file
```
import '@cypress/code-coverage/support'
```
Register tasks in your cypress/plugins/index.js file
```
module.exports = (on, config) => {
  require('@cypress/code-coverage/task')(on, config)
  
  // add other tasks to be registered here
  
  // IMPORTANT to return the config object
  // with the any changed environment variables
  return config
}
```
## Adding Istanbul
```
npm install --save-dev nyc
```

```
npm i istanbul-lib-coverage
```