- Install Atom or VS code
  - You can use your own editor but Atom or VS code is preferable.

- Install nodejs - 6.11.3
  - URL - https://nodejs.org/en/download/
  - Install apropriate version (in my case 64 bit windows)
  - Reopen the terminal > Confirm the installation using "node -v"
  - This installas npm by default which works as a pacakage manager for all node modules.

- Install bower - 1.8.2 (To manage front end dependencies)
  - Go to project dir - my case - E:/app
  - say - "npm install -g bower"
  - say "bower init" to create bower.json which will track your dependencies.
  - Say yes to all cmd line questions > Confirm bower.json at root level

- To run bower on widnows it needs git for windows - https://github.com/bower/bower#a-note-for-windows-users
  - Install from https://git-for-windows.github.io/ and keep it save

- Install Grunt - a tool that automates tasks
  - Install grunt-cli first > This will be helpful to install grunt plugins > say "npm install –g grunt-cli"

- Install Grunt plugin - Task runner
  - Now we can install grunt plugins which can be saved as a dependencies in pacakage.json
  - Intsall a main plugin of grunt - a taks runner > say "npm install grunt --save-dev"
  - This will be useful only in devlopment so we said --save-dev > Note that in package.json we've registered grunt automaticaaly under key devDependencies

- Install the project
	- Clone the project repo to local dir.
	- Run npm install
	- Run bower install

- Run commnads
	- Run json-server --watch db.json. If this failes intall json-server individually from npm.
	- Run npm start. If there is any error due to live-server, install live-server individually from npm.
	- Try to run grunt on seperate command line. If it fails make sure you have following grunt plugins installed
		- say "npm install grunt-sass --save-dev"
		- say "npm install grunt-contrib-watch --save-dev"
		- say "npm install grunt-contrib-copy --save-dev"

 +++ Referances
- https://shermandigital.com/blog/bootstrap-project-with-bower-and-grunt/
- for news tickler - http://www.iamrohit.in/jquery-bootstrap-based-responsive-news-ticker-plugin/
- For pagination - http://ngmodules.org/modules/angular-SimplePagination
- Gallery - https://blueimp.github.io/Gallery/
- Image place holder - http://placehold.it/200x560

* 