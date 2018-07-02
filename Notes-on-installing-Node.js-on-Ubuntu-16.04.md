Entry point for this is here: [How To Install Node.js on Ubuntu 16.04 (DigitalOcean)](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04)

```
$ sudo apt-get update
$ sudo apt-get install nodejs
$ sudo apt-get install npm
```

Then upgrade to the latest node version (see [here](https://askubuntu.com/questions/426750/how-can-i-update-my-nodejs-to-the-latest-version)):

```
$ sudo npm cache clean -f
$ sudo npm install -g n
$ sudo n stable
```

And upgrade npm to latest version (see [here](https://stackoverflow.com/questions/23393707/how-to-update-npm)):

```
$ sudo npm install npm -g
```

Check versions using the following commands:

```
$ nodejs --version
$ npm --version
```

At the time of writing we use the following version:

- Node.js v4.2.6
- npm v6.1.0