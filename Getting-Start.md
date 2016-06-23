#Node-Starter
We should setup the whole environment / tool-chain such as: eslint, babel, unit test & coverage, swagger API, etc when we start a Node project.  Node-Starter is used for the start point of a Node project (currently it is just support for hapi). 

##Support Version
* Node 4.4.x (LTS)
* Hapi 
* Restify #TODO

#NVM
* Install nvm on OSX
..<pre>curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.31.1/install.sh | ba</pre>
* Install Node 4.4.x
..<pre>nvm install v4.4.x</pre>

#Run project
```bash
$ git clone https://github.com/ankyhe/node-starter.git</code>
$ cd node-starter </code>
$ npm install
$ node start
> node_starter@0.0.1 start /Users/ankyhe/work/node-starter
> babel-node -- ./src/app.js
Server is started.  You could access http://localhost:3000/api/doc for documentation.
```
With iTerm in OSX, we could cmd+click the http://localhost:3000/api/doc to open it in browser.  Then we could use swagger-ui to test REST API.
![screenshot](http://g.recordit.co/vGCBztust9.gif)
If you wan to restart the server when there is any source code change, please use below command:
<pre>npm run start:watch</pre>
# ESLint
```bash
$ npm run lint
```
And also we could provide another command: 
<pre> npm run lint:watch</pre>
This command will detect any source code change and lint again.  
#Babel
babel-node & babel-cli are used to support most of ES6 (even ES7) features.  But for performance issues, currently Proxy/Reflect can't be supported by Babel.  Below is used features by Babel:
* import .. from ..

