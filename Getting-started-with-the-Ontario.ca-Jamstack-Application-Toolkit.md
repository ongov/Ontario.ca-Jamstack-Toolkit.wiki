# Introduction

This tutorial introduces the Ontario.ca Jamstack Application Toolkit through a sample project.

You will need the [current LTS release of Node.js](https://nodejs.org/en/) and [Git](https://git-scm.com/) to follow the instructions below.

A sample tutorial repo capturing progress at different stages is available at **[TKTK]**

# Installation

You will need a fresh copy of the Toolkit to work on this tutorial. The easiest way is to clone the project using Git, the source code management tool we use to develop the Toolkit:

```
git clone https://github.com/ongov/Ontario.ca-Jamstack-Application-Toolkit.git jamstack-toolkit-tutorial
cd jamstack-toolkit-tutorial
npm install
```

For other ways of installing the Toolkit if you do not use Git, please refer to the specific instructions for your operating system:

* [Installing on Mac](Installing-on-Mac)
* [Installing on Windows](Installing-on-Windows)

# Setting up a new project

The Toolkit includes a command line tool you can use to set up a new project from a fresh copy:

```
node jam-on.mjs new
```

You will be prompted to answer some questions. The tutorial assumes these answers are used:

```
This will remove any local Git information, and the example pages and components
? Proceed? (y/N)
Y

? What is the English-language subfolder for deployment? 
jamstack-tutorial

? What is the French-language subfolder for deployment? 
tutoriel-jamstack

? What is the NPM package.json name for this project (use lowercase, hyphens and
 underscores only)?
? What is the NPM package.json name for this project (use lowercase, hyphens and
 underscores only)? (new-jam-on-project) jamstack-tutorial

? What is a short description for this project? (New Ontario.ca Jamstack Toolkit
 project) Ontario.ca Jamstack Toolkit Tutorial Project
```

# Running the development server for the first time

You now have a newly created project to start work with. If you'd like to look around before beginning to make changes, you can run the development server using this command:

```
npm run serve
```

...then visit [http://localhost:8080](http://localhost:8080) in your browser to see the current application. In most cases, the development server will pick up changes you make automatically and reload. If you need to stop and restart it, you can do so using `Ctrl+C` and `npm run serve` again.

# Creating your first pages

# Modifying the main content layout

# Creating reusable components

# Using external APIs