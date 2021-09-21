Welcome to the mentored-prep set up wiki!

# Creating a new React App
## Installations
In order to create a new React app, the following dependencies need to be installed first:
* command line tools: `xcode-select --install`
* homebrew:
```
curl -fsSL -o install.sh https://raw.githubusercontent.com/Homebrew/install/master/install.sh
```
* node: `brew install node`

## Creating the project directory as a React App
Change directories until you're in the folder where you want your project to be! (use `cd [directory name]` until you get there). Then, use the following commands to create your project folder:
```
npx create-react-app project-name
cd project-name
npm start
```
For example, if I wanted my project to be called `personal-website`, I'd do
```
janelee@Janes-MBP ~ % cd Desktop
janelee@Janes-MBP Desktop % npx create-react-app personal-website
janelee@Janes-MBP Desktop % cd personal-website
janelee@Janes-MBP personal-website % npm start
```

## Configuring Visual Studio Code
Download [VSCode](https://code.visualstudio.com/download). The following extensions will be needed to support JavaScript/HTML/CSS, running code, linting, livesharing, and formatting
* BabelJS
* CodeRunner
* CSS Modules
* ES Lint
* HTML/CSS Support
* Liveshare
* Prettier
* Project Manager

## Running the app
Run `npm start` or `yarn start`\
This will run your React App on your localhost.

## Deployment (via Github pages)
See details at https://create-react-app.dev/docs/deployment/.
1. Configure the homepage in `package.json`: `"homepage": "https://url.com"`
2. Install gh-pages and configure deployment in `package.json`: `npm install --save gh-pages` or `yarn add gh-pages`
Under `"scripts"` in `package.json`:
```
"predeploy: "npm run build",
"deploy: gh-pages -d build"
```
3. Deploy the project: `npm run deploy`