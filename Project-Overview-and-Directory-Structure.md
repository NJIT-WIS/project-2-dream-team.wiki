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

_app.js: A custom App component wrapping all pages in the application. Use this file to include global styles, shared layout components, or global state providers.
index.js: The default homepage of the application, corresponding to the / route.
api: A directory for creating API routes in the Next.js application. Files within this directory are treated as API endpoints instead of pages.
posts: A directory containing pages related to blog posts, which may include dynamic routes.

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
*         name: The name of the project, which is "bookworm-light-nextjs" in this case.
*         author: The author of the project, which is "Themefisher."
*         version: The current version of the project, which is "2.0.0."
*         private: Indicates whether the project is private or not. It's set to false, which means it's not private.
*         license: The license under which the project is distributed, which is the MIT license in this case.

Scripts: These are commands that can be run via the terminal to perform specific tasks.
*         dev: Generates JSON files and starts the Next.js development server.
*         build: Generates JSON files and builds the application for production.
*         export: Builds and exports the application as static files.
*         cache-posts: Executes the cache-posts.js script to cache posts.
*         lint: Runs the Next.js linter.
*         start: Starts the Next.js production server.
*         prepare: Installs husky, a Git hooks tool.
*         test: Runs tests using Playwright.

Dependencies: These are the packages required for the application to function properly.
*         fs: A package to use the file system module in a secure way.
*         github-slugger: A package to generate URL-friendly slugs from strings.
*         globby: A package for working with file paths and glob patterns.
*         gray-matter: A package for parsing front matter from files.
*         marked: A package for parsing and compiling Markdown content.
*         next: The Next.js framework.
*         next-mdx-remote: A package for rendering MDX content in Next.js.
*         react: The React JavaScript library.
*         react-dom: The package that serves as the entry point for the DOM-related rendering paths in React.
*         react-gtm-module: A package for integrating Google Tag Manager in React applications.
*         react-icons: A package for using various icon sets in React applications.
*         rehype-slug: A package for adding slugs to headings in HTML.
*         remark-gfm: A package for parsing GitHub Flavored Markdown.

devDependencies: These are the packages required for development purposes but not needed in production.
*         @playwright/test: A package for running Playwright tests.
*         @tailwindcss/forms: A plugin for styling forms with Tailwind CSS.
*         @tailwindcss/typography: A plugin for styling typography with Tailwind CSS.
*         autoprefixer: A package for automatically adding vendor prefixes to CSS.
*         date-fns: A package for working with dates in JavaScript.
*         date-fns-tz: A package for working with dates and time zones in JavaScript.
*         dotenv: A package for loading environment variables from a .env file.
*         eslint: A package for linting JavaScript code.
*         eslint-config-next: The Next.js-specific ESLint configuration.
*         husky: A package for managing Git hooks.
*         jshint: A package for linting and reporting problems in JavaScript code.
*         playwright: A package for browser automation and testing.
*         postcss: A package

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
![Screenshot 2023-04-10 at 9 28 53 PM](https://user-images.githubusercontent.com/111255700/231031782-d15759e1-13fe-4b22-9fce-d70417cd6fb3.png)


## Directories and Files
1. Documentation files: README.md, README.md 2, and Team productivity log.md.
2. cache: Contains cached data, like data.js.
3. components: Contains React components for various UI elements, such as headers, footers, banners, and more.
4. config: Configuration files for the site, like contactForm.json, menus.json, site.config.json, and subscription.json.
5. content: Markdown files for the site's content, including pages and blog posts. This directory has subdirectories for author and blog and additional pages like archive.md, elements.md, and privacy.md.
6. jsconfig.json: Provides information about the JavaScript project to the IDE or editor.
7. libs: Utility functions for fetching content, like getAuthors.js, getPosts.js, and getSinglePage.js.
8. next.config.js: Configuration file for the Next.js framework.
9. node_modules: Contains dependencies installed from npm or yarn.
10. package-lock.json and package.json: Files for managing the project's dependencies and scripts.
11. pages: Contains the actual pages of the website, built using Next.js. The new structure adds more pages like home-02.js, home-03.js, and privacy.js, as well as subdirectories for author, blog, categories, and tags.
12. playwright.config.js: Configuration file for Playwright testing.
13. pnpm-lock.yaml: Lock file for managing dependencies with pnpm (alternative to npm or yarn).
14. public: Contains static assets like images and JavaScript files.
15. reports: Contains test reports for various devices and browsers.
16. scripts: Contains utility scripts, like cache-posts.js.
17. styles: Contains SCSS stylesheets for the site's design, including a new globals.scss file.
18. tests: Contains test files for the project, like page_titles.spec.js and pages.json.
19. utils: Utility functions for various purposes, such as formatDate.js, readingTime.js, sortByDate.js, and truncateString.js.

## Conclusion
The new template and directory structure provide an organized way to manage our project's content, components, styles, and configurations. It also includes additional pages and features, making it more robust and versatile for our needs.
