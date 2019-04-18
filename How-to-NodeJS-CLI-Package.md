Tired of writing shell scripts?

Want to run a custom node package anywhere on your system instead?

Here's how!

1. Create an empty project folder and initialize it
```
  mkdir my-cool-command
  cd my-cool-command
  npm init
```

2. Create the main package file you selected during initialization, default is index.js
```
  touch index.js
```

3. Add the following at the top of index.js to tell the operating system to run it with node
```
  #!/usr/bin/env node
```

4. Make it do something cool
```
  console.log("Hello, super-cool, world!")
```

5. Add a bin field to package.json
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

6. Install the package globally by running ```npm install -g``` from inside the package directory

7. You can now run ```my-cool-command``` from anywhere.