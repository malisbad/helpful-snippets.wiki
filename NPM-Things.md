# NPM related snippets

### Get a license dump
Run this from the `node_modules` directory. Taken from [here](https://stackoverflow.com/questions/16274841/output-all-licenses-of-installed-node-js-libraries)  
`ls | sed 's/$/\/package.json/' | xargs grep '"license[s]*"' -A 3 > license-dump.txt`