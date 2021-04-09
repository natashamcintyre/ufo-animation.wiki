npm installations done:
```
npm install canvas # Needed to enable tests
npm install eslint --save-dev
npx eslint --init
npm install eslint @babel/core @babel/eslint-parser --save-dev
npm install eslint-plugin-only-warn --save-dev
npm install eslint-plugin-react-hooks --save-dev
```

I have since removed the babel parser and it still works fine.

The only-warn plugin needed removing due to issues on heroku.

Also needed to include "node": true in the "env" section in eslintrc.js.
