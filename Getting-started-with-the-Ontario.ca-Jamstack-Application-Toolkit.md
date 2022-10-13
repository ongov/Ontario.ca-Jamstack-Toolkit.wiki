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

Once you've cloned the toolkit, you can configure your copy to provide a foundation for your Ontario.ca application. This is easy to do with a command from the Toolkit's command line interface (CLI): `node jam-on.mjs new`

This command brings up an interactive prompt that asks you questions about the application you want to build. After you enter all the information, the CLI uses your answers to automatically configure your new Ontario.ca application.

Let’s work through the steps in this process:

1. Open the command line, and use the `cd` command to change directories into the folder you created by cloning the Toolkit. For example, if you cloned the Toolkit onto your desktop, you might enter:

```
cd ~/Desktop/Ontario.ca-Jamstack-Application-Toolkit
```

2. Run the following command from the command line. This will start up the interactive prompt to help you configure a new Ontario.ca application.

```
node jam-on.mjs new
```

3. The first prompt lets you know that the configuration process will remove any pre-existing configuration that came with your Toolkit clone. Enter `Y` to acknowledge this and continue with the configuration process.

```
This will remove any local Git information, and the example pages and components
Proceed? (y/N)
✔ Y
```

4. When the prompt asks, **What is the English-language subfolder for deployment?**, enter the English name for your application. This name will also provide the English URL for your app on Ontario.ca. For example, we'll use `jamstack-tutorial` for this tutorial, which will mount the English application at Ontario.ca/jamstack-tutorial.

```
What is the English-language subfolder for deployment? 
✔ jamstack-tutorial
```

5. When the prompt asks, **What is the French-language subfolder for deployment?**, enter the French name for your application. Like the English name, the French name you select will also provide the French URL for your app on Ontario.ca. We'll use `tutoriel-jamstack`.

```
What is the French-language subfolder for deployment? 
✔ tutoriel-jamstack
```

6. When the prompt asks, **What is the NPM package.json name for this project (use lowercase, hyphens and underscores only)?**, provide a name to identify your application to the systems that will integrate your application with the rest of Ontario.ca. For this tutorial, we'll use the same name as our English subfolder name, `jamstack-tutorial`.

```
What is the NPM package.json name for this project (use lowercase, hyphens and underscores only)?
✔ jamstack-tutorial
```

7. When the prompt asks, **What is a short description for this project?**, provide a short, one-line summary of your application.
```
What is a short description for this project?
✔ Ontario.ca Jamstack Toolkit Tutorial Project
```

You now have a configured project to start building with!

# Running the development server for the first time

You’ve configured the code for your app, but what does it actually look like in a web browser like Safari or Google Chrome? To find out, you’ll first need to start up your app's local development server.

The development server is useful for when you’re working on your app from your own computer. When your development server is running, you can use a web browser to interact with your local copy of your app, test out changes to your code, and make sure that it works before you publish a new version of your app to Ontario.ca.

To start up your development server, do the following:

1. In the command line, make sure you're in the directory you created when you cloned the Toolkit. If not, use the `cd` command to change into the directory:

```
cd ~/Desktop/Ontario.ca-Jamstack-Application-Toolkit
```

2. From your site directory, start the development server by running the following command:
```
npm run serve
```

3. Open your web browser and navigate to [http://localhost:8080](http://localhost:8080) to see your application.

You’ll be able to visit the site locally at `http://localhost:8000/` for as long as the development server is running. In many cases, when you make changes to the code in your project, the development server will automatically detect those changes and reload the app in the web browser.

To stop running the development server, go back to your command line window and press `ctrl+c.` To start it again, run `npm run serve` again.

# Modifying pages and main content layout

A newly created project has two beginning pages created automatically, one for English and one for French. In your project directory if you've followed the instructions above, the source code for these pages will be located at:
* `/src/jamstack-tutorial.njk` (English)
* `/src/tutoriel-jamstack.njk` (French)

And when running the development server, the pages rendered from the source are available at:
* `http://localhost:8080/jamstack-tutorial/` (English)
* `http://localhost:8080/tutoriel-jamstack/` (French)

Let's take a look at the source code in `jamstack-tutorial.njk` in detail to understand more about how to create and modify pages:
```
---
layout: core/layout.njk
title: "Ontario.ca Jamstack Application Toolkit"
fr_page_url: "/tutoriel-jamstack"
date: 2022-09-29T17:21:21.018Z
published_date: 2022-09-29T17:21:21.018Z
---
English Page.
```

The first part of the page between the two `---` dividers is referred to as [front matter data](https://www.11ty.dev/docs/data-frontmatter/) and is used to supply options needed to render the page. After the second `---` divider is the content unique to this page, which you will see is quite short.

For now, we'll ignore other parts of the front matter except the `layout` value, and come back to them later where appropriate. 

All non-unique elements of a page are supplied by referencing a layout template, as in the first line of the front matter: `layout: core/layout.njk`. Let's take at the source code of that file in `/src/_includes/core/layout.njk`:

```
<!DOCTYPE html>
<html lang="{{ lang or 'en' }}">
    <head>
    <title>{{ title }}</title>
    <link href="{{ globals.assetsRoot }}/css/style.css" rel="stylesheet" />
    {% include "app/_head_custom.njk" %}
    </head>
    <body>

    {% include "core/_icon_definitions.njk" %}
    {% include "core/_header.njk" %}
    {% include "app/_main_content.njk" %}
    {% include "core/_footer.njk" %}
    </body>
</html>
```

This layout template and other template files throughout the project are written using the [Nunjucks template language](https://www.11ty.dev/docs/languages/nunjucks/), one of several different template languages supported by [Eleventy](https://www.11ty.dev/docs/languages/). All template files should be placed in the `src/_includes` directory, and can then be included when creating pages using the Nunjucks `include` directive: `{% include "app/_main_content.njk" %}`

> You will see folders and files whose names include `core` and `app` throughout your project. We'll discuss this convention in more detail later, but for now what's important to know is the files whose names or parent folder names include `core` should not be modified.

You are in full control of the page template between the header and footer, and can modify the template file `/src/_includes/app/_main_content.njk` to change elements or layout. Let's do that now and look at the source code of `_main_content.njk`:

```
<div class="ontario-row">
    <div class="ontario-column ontario-small-12">
        <h1>{{ title }}</h1>
    </div>
</div>
<div class="ontario-row maincontent__container">
    <div class="ontario-column ontario-small-12">
        {{ content | safe }}
    </div>
</div>
```

You will see this template looks like a standard fragment of HTML except in two places:
* `<h1>{{ title }}</h1>`
* `{{ content | safe }}`

In both cases, the double curly braces will be replaced with the referenced values:
* In the first case, with the `title` value from the page front matter
* In the second case, with the actual content of the page

> In the case of `{{ content | safe }}`, the `safe` part after the `|` is a [filter](https://www.11ty.dev/docs/filters/) indicating that this content is safe to insert without escaping HTML or Javascript. Only use `safe` for content under your control, such as other page templates that are part of your project source.

First, let's modify the content of `jamstack-tutorial.njk` to what's below:

```
---
layout: core/layout.njk
title: "Ontario.ca Jamstack Application Toolkit Tutorial"
creator: <yourFirstName>
fr_page_url: "/tutoriel-jamstack"
date: 2022-09-29T17:21:21.018Z
published_date: 2022-09-29T17:21:21.018Z
---
<p>Welcome to the Ontario.ca Jamstack Application Toolkit Tutorial!</p>

<p>This version of the tutorial is being worked on by {{ creator }}.</p>
```

If you're running your development server, you won't need to restart it or reload the page to see these changes happen in your browser version of the page.

Let's also modify `_main_content.njk`:
```
<div class="ontario-row">
    <div class="ontario-column ontario-small-12">
        <h1>{{ title }}</h1>
    </div>
</div>
<div class="ontario-row maincontent__container">
    <div class="ontario-column ontario-small-7">
        {{ content | safe }}
    </div>
    <div class="ontario-column ontario-small-5">        
        [sidebar content will go here later!]
    </div>
</div>
```

When running the development server, these changes will be picked up and reloaded automatically.

In this section, we've seen two key parts of building your own applications based off the Jamstack Toolkit:
* Modifying individual page content in `jamstack-tutorial.njk`
* Modifying global elements between the header and footer in `_main_content.njk`

# Creating reusable components

After the last step, we have a sidebar in our layout, but nothing in it. We'll create a reusable component to place in the sidebar now.

First, create a new file:
* `/src/_includes/app/components/_sidebar.njk`

> In organizing our code in both the Jamstack Toolkit and this tutorial, we follow the convention that reusable components are placed in a subfolder called `components`. This isn't required by Eleventy, but it helps us keep our project organized.

Second, add the following code to that file:
```
<h2>Hello, World!</h2>
<p>This sidebar is just an example of building a reusable component right now. It's not very exciting.</p>
<p>We have access to all the front matter data of the parent page in this component:</p>
<ul>
<li><strong>Page Title: </strong>{{ title }}</li>
<li><strong>Page Creator: </strong>{{ creator }}</li>
</ul>
```

Finally, we'll update `_main_content.njk` to include this new component:
```
<div class="ontario-row">
    <div class="ontario-column ontario-small-12">
        <h1>{{ title }}</h1>
    </div>
</div>
<div class="ontario-row maincontent__container">
    <div class="ontario-column ontario-small-7">
        {{ content | safe }}
    </div>
    <div class="ontario-column ontario-small-5">        
        {% include "app/components/_sidebar.njk" %}
    </div>
</div>
```

As the component itself admits, it's not very exciting just yet, but it does have access to data from the parent page's front matter. We'll work with this component in the next few steps to make it more interesting!

# Translation and locale files

# Using external APIs