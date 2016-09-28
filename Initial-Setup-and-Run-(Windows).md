Here is how to get the webapp up and running to test on a Windows PC.

* Download the [Windows Installer](http://nodejs.org/#download) for Node.js directly from the [nodejs.org](https://nodejs.org) web site.

* Create a folder somewhere to store the webapps files. Inside of that folder, hold shift and right-click and click "open command prompt here"

* Within the command prompt run the following
```bash
npm install -g gulp bower && npm install && bower install
```

* Then whenever you want to serve the webapp for testing run this in the same directory
```bash
gulp serve
```