Welcome to the AngularFirst wiki!

To Create a new Angular app, use angular cli and node.js Link 

Open Powershell from a folder (_Ctrl+Shift+RightClick_) type command : `ng new AngularFirst` Next it asks for Add Angular Routing, Enter Y for yes, For Stylesheet selection, select css

It will Create a folder with Named 'AngularFirst'

Open this folder with your editor. I am using vscode

Open Powershell terminal from vscode. 
run command `ng serve --port 4205` 
Above command , compile your initial code and start a port 4205 to Launch your application. 

Open url [http://localhost:4205/](http://localhost:4205/) to see your starter app with Angular 7

till time, I haven't made any changes with AngularFirst.

Angular CLI by default created folders and files to setup your initial project. 

Folder: **e2e**:- This folder is used to test end to end testing of your app. for More details: [e2e](https://www.google.com/search?ei=YI7_XJ2MEs2t5wK3iIHIDA&q=e2e+angular&oq=e2e+a&gs_l=psy-ab.1.0.0i67l4j0l6.4581.4957..6522...0.0..0.356.708.3-2......0....1..gws-wiz.......0i71j0i131i67.CrT0re3JBGQ)

**src**
src folder is the main folder which contains all the required files of your app.
_**src/app**_: root folder for your angular app, which is containing following files:
app.component.html:- html file for your root application
app.component.css:- css file for app.component.html
app.component.ts:- typescript file which contains logic for app.component.html. It's like a javascript file where you can write script to execute with app.component.html
app.component.spec.ts:- test file for app.component.html
**app.module.ts** :- it's bootstrapper file which contains all the included module for your app. It's main file , whenever you create a new component, class or service file, you need to include here.

**src/assets**:- it contains all the resource files like images etc..
_**src/environments**_:- it contains information for production or development environment variables.

_**index.html**_:- it's your main html file which redirect you to app.component.html, `<app-root></app-root>`
Style.css:- global css for whole app
package.json:- json file containing information for app like name, version, etc..

_**Now, time to do your first change**_
Open app.component.html, and replace with following 
<!--The content below is only a placeholder and can be replaced.-->
`<div style="text-align:center">`
  `<h1>`
    `Welcome to {{ title }}!`
  `</h1>`
  
`</div>`
`<h2>Here are some links to help you start: </h2>`
`<ul>`
  `<li>`
    `<h2><a target="_blank" rel="noopener" href="https://github.com/ashriv2020/AngularFirst">Angular7 app from scratch</a></h2>`
  `</li>`
  `<li>`
    `<h2><a target="_blank" rel="noopener" href="https://angular.io/cli">CLI Documentation</a></h2>`
  `</li>`
  `<li>`
    `<h2><a target="_blank" rel="noopener" href="https://blog.angular.io/">Angular blog</a></h2>`
  `</li>`
`</ul>`

`<router-outlet></router-outlet>`

reload your app from browser using [http://localhost:4205/](http://localhost:4205/)
you will see your changes.



