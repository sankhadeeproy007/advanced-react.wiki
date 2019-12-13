## Coding guidelines [W.I.P.]

Before committing any new code to the code base, please ensure that the following guidelines are followed. This might be a bit annoying, but it'll make life easier for us as well as newer devs if/when they join. 
We'll also add wikis for separate modules (like login, watchlist, subscription etc)...
***

### PropTypes
Please make sure that we use PropTypes in the correct manner along with `defaultProps`.
Take a look at [this](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/require-default-props.md) guide here to see how it works. 

### import-order
To make the code more readable and easy to navigate, we should sort our import statements as per the guide [here](https://github.com/benmosher/eslint-plugin-import/blob/master/docs/rules/order.md). **TLDR:** Make sure that imports from `node_modules` come right at the top of the file, then the imports from relative paths. Also add an empty line before each group ([example](https://github.com/benmosher/eslint-plugin-import/blob/master/docs/rules/order.md#newlines-between-ignorealwaysalways-and-inside-groupsnever)).