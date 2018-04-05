Welcome to the CoreUI-Vue wiki!

FAQ:
###### 1. `No such file or directory error` in `node_modules/`...  
_sometimes things go wrong with `npm install`_  
try:

- remove `node_modules` directory
- remove `package-lock.json` file
- then `npm install`

###### 2. Unable to start with this project
_assuming that you've got node & npm installed properly_  
try this way:
````bash
cd Vue_Starter  
npm install
npm start
````

###### 3. How to start vue after doing `npm run build`?  
Built files are meant to be served over an HTTP server. 