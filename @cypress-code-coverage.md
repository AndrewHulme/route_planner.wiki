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

{
  "scripts": {
    "test": "nyc mocha"
  }
}
```

```
npm i istanbul-lib-coverage
```
## Install this module as a dev dependency
```
$ npm i -D @cypress/instrument-cra
```
+ @cypress/instrument-cra@1.0.0
Second, require the module when running react-scripts start command using -r or its full alias --require option.
```
{
  "scripts": {
    "start": "react-scripts -r @cypress/instrument-cra start"
  }
}
```
## To add a code coverage badge to project
```
npm i -D check-code-coverage
```