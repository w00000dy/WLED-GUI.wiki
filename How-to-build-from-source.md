# How to build from source

## Prerequisites:
Before proceeding with building WLED-GUI from source you need to install [Node.js](https://nodejs.org/en/download/) (version 14 or higher).<br>
To check that Node.js was installed correctly, type the following commands in your terminal client:<br>
```
node -v
npm -v
```
Also you need to install [GIT](https://git-scm.com/downloads).

## Clone repository
To clone the repository, execute the following command in your terminal:
```
git clone https://github.com/WoodyLetsCode/WLED-GUI.git
```

## Install dependencies
To install the dependencies, execute the following command in your terminal:
```
npm install
```

## Start program
To start the program, execute the following command:
```
npm start
```

## Build for Windows
To build the app, execute the following command:
```
npm run "build windows"
```

## Build for Linux
To build the app, execute the following command:
```
npm run "build linux"
```

## Build for MacOS
To build the app, execute the following command:
```
npm run "build mac"
```

## ⚠️ Info
Don’t expect that you can build app for all platforms on one platform.