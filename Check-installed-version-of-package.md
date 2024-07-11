To check the installed version of a package in your project, such as `react-router-dom`, you can use several methods:

### Method 1: Using `npm list`

Run the following command in your terminal:
```bash
npm list react-router-dom
```
This command will show the version of `react-router-dom` installed in your project.

### Method 2: Check `package.json`

Open the `package.json` file in the root directory of your project. You will find the version of `react-router-dom` listed under `dependencies` or `devDependencies`.
```json
{
  "dependencies": {
    "react-router-dom": "^6.14.1" // Example version
  }
}
```

### Method 3: Using `npm info`

Run the following command in your terminal:
```bash
npm info react-router-dom version
```
This command will show the latest version available on the npm registry, but not necessarily the version you have installed. To see the version you have installed, use the `npm list` method mentioned above.

### Method 4: Using `npm ls`

You can also get a more detailed view of all installed packages and their dependencies with:
```bash
npm ls
```
This will list all installed packages and their versions in a tree structure.

### Example Command Usage

For instance, if you have installed `react-router-dom` and you want to check its version, you can run:
```bash
npm list react-router-dom
```
And you might see an output like:
```
my-project@1.0.0 /path/to/my-project
└── react-router-dom@6.14.1
```

Alternatively, checking your `package.json`:
```json
{
  "dependencies": {
    "react-router-dom": "^6.14.1"
  }
}
```

Using these methods, you can easily determine the installed version of any npm package in your project.