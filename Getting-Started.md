### Installation

Assuming you have already installed [Node.js](https://nodejs.org/), create a directory to hold your library and make that your working directory.

```bash
$ mkdir mylibrary
$ cd mylibrary
```

Use the `npm init` command to create a `package.json` file for your library. For more information on how `package.json` works, see [Specifics of npm’s package.json handling](https://docs.npmjs.com/files/package.json).

```bash
$ npm init
```

This command prompts you for a number of things, such as the name and version of your library. For now, you can simply hit ENTER to accept the defaults for most of them, with the following exception:

- entry point: (index.js)
  Enter `main.js`, or whatever you want the name of the main file to be. If you want it to be `index.js`, hit ENTER to accept the suggested default file name.

Now install your library and save it in the dependencies list. For example:

```bash
$ npm install mylibrary
```

These steps will install and set up your library for usage within a Node.js project.
