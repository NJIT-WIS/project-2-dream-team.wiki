# Project Overview

This Next.js project is a web application that includes reusable components, utility libraries, API routes, and test files. The following sections provide an overview of the project's directory structure and each directory's purpose.

## Components
The components directory contains reusable React components for the application. Components are the building blocks of a React application and allow the creation of reusable pieces of UI.

date.js: A component handling the formatting and display of dates.
layout.js: A layout component wrapping the main content and including common elements like headers and footers.
layout.module.css: A CSS module file containing styles specific to the layout.js component.

## Lib
The lib directory contains utility functions or libraries used throughout the application.

posts.js: A utility file containing functions related to fetching, parsing, or manipulating blog post data.

## Node Modules
The node_modules directory contains all third-party packages and their dependencies installed via npm (Node Package Manager). Do not modify the contents of this directory directly.

## Pages
The pages directory contains the actual pages of the Next.js application. Each JavaScript file in this directory corresponds to a route in the application. Next.js uses file-based routing, so the file structure determines the available routes.

In the Pages directory, there are multiple files and subdirectories. Below is the explain the purpose of each file and their respective code:

1. **index.js**
This file defines the HomePage component, which serves as the main page of the application. It imports the Header and Footer components, and renders them alongside the content of the home page, including headings, paragraphs, images, and buttons that link to the "Blogs" and "About" pages.
**index.js: The default homepage of the application, corresponding to the / route.**

2. **[regular].js**
This file defines the RegularPages component, which is responsible for rendering different types of pages based on their layout. It imports various layout components, such as NotFound, About, Base, Contact, Default, and PostSingle. Depending on the layout specified in the front matter of the Markdown file, the RegularPages component renders the appropriate layout. The getStaticPaths and getStaticProps functions are used to generate the paths for all regular pages and fetch their respective data.

3. **blog.js**
This file imports the BlogPagination component and the getStaticProps function from the [slug].js file located inside the "page" subdirectory. It also imports the Footer component. The BlogPagination component is exported as the default export, along with the getStaticProps function.

4. **Page Subdirectory and [slug].js inside it**
This file defines the BlogPagination component, which is responsible for rendering paginated blog posts. It imports components such as Pagination, Base, and Posts. The component takes the posts, authors, currentPage, and pagination properties as input and displays a list of paginated blog posts. The getStaticPaths function generates the paths for all paginated blog pages, while the getStaticProps function fetches the data for each page, including the posts, authors, and pagination settings.

5. **_app.js**
This file defines the App component, which is the top-level component in a Next.js application. It imports styles, theme settings, and configurations, and wraps the main application component with the JsonContext. It also sets up Google Fonts, Google Tag Manager, and some metadata for the application. The main component (Component) is rendered with its respective pageProps.

6. **_document.js**
This file customizes the default server-rendered HTML document structure. It defines the Document component, which sets up the Html, Head, and Body structure for the entire application. It includes favicon, theme meta tags, and other configurations from the config object.

7. **404.js**
This file defines the NotFound page component, which renders a custom 404 error page when a user navigates to a non-existent route. The getStaticProps function fetches data for the NotFound page.

8. **search.js**
This file defines the SearchPage component, which is responsible for rendering search results based on a user's query. It imports necessary components and functions to filter and display the search results. The component fetches the search keyword from the router's query object and filters the posts based on various criteria, such as title, categories, tags, and content. The getStaticProps function fetches the authors' data, which is passed as a prop to the SearchPage component.


## Public
The public directory contains static assets like images, favicons, or other files that are served directly by the Next.js server.

favicon.ico: The favicon file that browsers use to display a small icon in the address bar or browser tabs.
images: A directory containing images used in the application.

## Styles
The styles directory contains global or utility CSS files for the application.

global.css: A global CSS file containing styles applied to the entire application.
utils.module.css: A CSS module file containing utility classes or styles that can be imported and used in components.

## Tests
The tests directory contains test files for the application, such as unit tests, integration tests, or end-to-end tests.

page_titles.spec.js: A test file containing tests related to page titles.
pages.json: A JSON file containing a list of pages and their expected titles, used in the page_titles.spec.js test.

## Reports
The reports directory contains Lighthouse audit reports for the application, which can help identify performance, accessibility, and best practice issues.

## Additional Files

### README.md: 
A Markdown file containing documentation or instructions about the project.

### package.json: 
A JSON file defining the project's metadata, dependencies, and scripts.

This JSON file is a package.json file, which is an essential part of any Node.js project. It contains metadata about the project, scripts, dependencies, and development dependencies. Let's break down the different sections:

Metadata: These fields provide general information about the project.
* name: The name of the project, which is "bookworm-light-nextjs" in this case.
* author: The author of the project, which is "Themefisher."
* version: The current version of the project, which is "2.0.0."
* private: Indicates whether the project is private or not. It's set to false, which means it's not private.
* license: The license under which the project is distributed, which is the MIT license in this case.

Scripts: These are commands that can be run via the terminal to perform specific tasks.
* dev: Generates JSON files and starts the Next.js development server.
* build: Generates JSON files and builds the application for production.
* export: Builds and exports the application as static files.
* cache-posts: Executes the cache-posts.js script to cache posts.
* lint: Runs the Next.js linter.
* start: Starts the Next.js production server.
* prepare: Installs husky, a Git hooks tool.
* test: Runs tests using Playwright.

Dependencies: These are the packages required for the application to function properly.
* fs: A package to use the file system module in a secure way.
* github-slugger: A package to generate URL-friendly slugs from strings.
* globby: A package for working with file paths and glob patterns.
* gray-matter: A package for parsing front matter from files.
* marked: A package for parsing and compiling Markdown content.
* next: The Next.js framework.
* next-mdx-remote: A package for rendering MDX content in Next.js.
* react: The React JavaScript library.
* react-dom: The package that serves as the entry point for the DOM-related rendering paths in React.
* react-gtm-module: A package for integrating Google Tag Manager in React applications.
* react-icons: A package for using various icon sets in React applications.
* rehype-slug: A package for adding slugs to headings in HTML.
* remark-gfm: A package for parsing GitHub Flavored Markdown.

devDependencies: These are the packages required for development purposes but not needed in production.
* @playwright/test: A package for running Playwright tests.
* @tailwindcss/forms: A plugin for styling forms with Tailwind CSS.
* @tailwindcss/typography: A plugin for styling typography with Tailwind CSS.
* autoprefixer: A package for automatically adding vendor prefixes to CSS.
* date-fns: A package for working with dates in JavaScript.
* date-fns-tz: A package for working with dates and time zones in JavaScript.
* dotenv: A package for loading environment variables from a .env file.
* eslint: A package for linting JavaScript code.
* eslint-config-next: The Next.js-specific ESLint configuration.
* husky: A package for managing Git hooks.
* jshint: A package for linting and reporting problems in JavaScript code.
* playwright: A package for browser automation and testing.
* postcss: A package

### package-lock.json: 
A JSON file generated by npm containing the exact version and dependency tree of installed packages. Commit this file to version control to ensure consistent dependency installation.

### playwright.config.js: 
A configuration file for the Playwright testing framework, which can be used for end-to-end testing of the application.

### pnpm-lock.yaml: 
A lockfile generated by pnpm, an alternative package manager for Node.js. If you are using npm, you can safely ignore or remove this file.

# Project Directory Structure 

Note the change below after Template Pick from https://themeforest.net/

This GitHub Wiki page provides an overview of the project's directory structure and its contents.

## Overview



## Directories and Files
* README.md: This file contains the documentation for the project, which usually includes an introduction, setup instructions, and usage guidelines.

*Team productivity log.md: This file likely contains notes or logs related to the team's productivity, such as completed tasks, issues encountered, and resolutions.

*cache: This directory contains cached data, which can improve the performance of the application.

*config: This directory contains various configuration files, such as settings for menus, social media integration, and themes.

*content: This directory contains the content of the website in Markdown format, including posts, pages, and author information.

*context: This directory contains state management-related code, possibly using React Context API.

*jsconfig.json: This file contains settings for JavaScript code, such as module resolution and type checking.

*json: This directory contains JSON files, which may be generated from the Markdown content files.

*layouts: This directory contains the layout components for the application, including pages, components, partials, and shortcodes. These components define the structure and style of the website.

* lib: This directory contains utility functions and libraries used throughout the application, such as parsers, generators, and other helper functions.

* next.config.js: This file contains the configuration for the Next.js framework.

* package-lock.json and package.json: These files contain the project's dependencies and metadata.

* pages: This directory contains the main pages of the application, including dynamic routes for authors, categories, tags, and slugs.

* playwright.config.js: This file contains the configuration for Playwright, which is a browser automation library often used for testing.

* postcss.config.js: This file contains the configuration for PostCSS, a tool for transforming CSS.

* public: This directory contains public assets, such as images and the robots.txt file.

* scripts: This directory contains scripts used for tasks like caching posts.

* styles: This directory contains the SCSS style files for the application, including base styles, components, and utilities.

* tailwind.config.js: This file contains the configuration for Tailwind CSS, a utility-first CSS framework.

* tests: This directory contains test files for various aspects of the application, such as page titles, descriptions, and Open Graph metadata.

1. **pages.json**: 

**It is a configuration file that contains metadata for each of the pages on your website.** This metadata is used to provide descriptive information about the pages, which can be helpful for various purposes, such as SEO, social media sharing, and testing.

Here's a breakdown of the properties in the pages.json file:

* **path**: The URL path of the page on your website.
* **title**: The title of the page, usually displayed in the browser's title bar or tab.
* **description**: A brief description of the page's content, often used by search engines for displaying search results.
* **ogTitle**: Open Graph title, used by social media platforms when displaying shared content from your website.
* **ogDescription**: Open Graph description, used by social media platforms when displaying shared content from your website.

In pages.json file, there are six objects in the pages array, each representing a different page on the website. Each object contains the properties mentioned above.

## Conclusion
The new template and directory structure provide an organized way to manage our project's content, components, styles, and configurations. It also includes additional pages and features, making it more robust and versatile for our needs.
