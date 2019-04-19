Tired of writing shell scripts?

Learn how to create a custom NPM package that can be run on the command line.

## Setup

Create an empty project folder and initialize it:
```
mkdir my-cool-command
cd my-cool-command
npm init
```

Create the main package file you selected during initialization, default is index.js:
```
touch index.js
```

Add the following at the top of index.js to tell the operating system to run it with node:
```
#!/usr/bin/env node
```

Make it do something cool:
```
console.log("Hello, super-cool, world!")
```

Add a bin field to package.json:
```
"bin": {
  "my-cool-command": "index.js"
}
```
Note that this doesn't have to be the name of the project.  You can put whatever you want, for example...
```
"bin": {
  "my-super-cool-command": "index.js"
}
```
Or, you could specify multiple commands...
```
"bin": {
  "my-cool-command": "index.js",
  "my-super-cool-command": "another-file.js"
}
```
Whatever you put on the left-hand side, will end up being symlinked as the command(s) you'll type at the CLI to run your package.

Install the package globally by running ```npm install -g``` from inside the package directory.  You'll see how the symlinks are created from the output.
```
/usr/local/bin/my-cool-command -> /usr/local/lib/node_modules/my-cool-command/index.js
+ my-cool-command@1.0.0
added 1 package from 1 contributor in 0.069s
```

You can now run ```my-cool-command``` from anywhere and will see it when listing global node packages with ```npm ls -g --depth 0```.
```
/usr/local/lib
├── @angular/cli@7.3.6
├── my-cool-command@1.0.0 -> /Users/john/Projects/my-cool-command
├── npm@6.9.0
└── typescript@3.3.4000
```

## Referencing Source Files
To create more complex packages, such as one that provides scaffolding for new web-development projects, we'll need to reference or copy source files.

Store all these files in a directory, such as ```/src```.
```
mkdir src
```

To reference the current working directory use ```process.cwd()```.
```
const currentDir = process.cwd()
```

To reference your source files, which will be installed to the global ```node_modules``` directory, use ```__dirname```.
```
const sourceDir = `${__dirname}/src`
```

As of NodeJS v.8.5.0, you can use ```fs.copyFile()``` to easily copy files.
```
const fs = require('fs')

const currentDir = process.cwd()
const sourceDir = `${__dirname}/src`

let fileToCopy = `${sourceDir}/file.js`

fs.copyFile(fileToCopy, sourceDir, (err) => {
  if (err) throw err
  console.log(`Created ${fileToCopy}!`)
})

```

## Publishing
Publishing your new package is probably the easiest part.

- Create a free account on [npmjs.org](https://www.npmjs.com/)
- Run ```npm login```
- Run ```npm publish``` from within your package's top-level directory

## Uninstalling
If you're done testing or just don't want the command in your global space anymore, simply uninstall it like any other global node package
```
npm uninstall -g my-cool-command
```