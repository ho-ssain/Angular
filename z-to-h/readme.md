#

## Q-1: What is Angular?

--> an open source js framework.
--> created and maintained by google.
--> completely written in ts.
--> commonly used for single-page-app and now also support server-side-rendering.

## Q-2: What is TypeScript?

--> it's a superset of js.
--> enhanced version of js with additional features.
--> gets compiled to js at the end.

## Q-3: Why do we need a Framework?

--> Easy for maintaining code.
--> Easy to structure our code in modules.
--> Code Reuse.
--> Everything in one place.

## Q-4: Why should we use Angular?

--> It's a complete framework.
--> It's typescript based
--> powerful cli.
--> 2 way binding
--> mvc framework
--> uses DI.

## Q-5: SPA vs TWA?

--> A traditional web application reloads the entire page every time the user navigates or submits data.
    How it works -->
    User requests a page (e.g., /login)
    Server processes the request
    Server generates HTML
    Browser loads a new page

--> An SPA loads one HTML page once, then dynamically updates the content using JavaScript without reloading the page.
    How it works -->
    Browser loads a single index.html
    JavaScript framework takes control
    API calls fetch data
    DOM updates dynamically

## Q-6: Can you explain the startup flow of an Angular application when running ng serve?

--> When we run ng serve, Angular follows a defined startup flow:

    First, the Angular CLI starts a development server using Webpack/Vite and compiles the application in memory. The app is then served at http://localhost:4200.

    When a user opens the application in the browser, the browser loads index.html first. This file contains the root element, typically <app-root>, but at this point Angular is not running yet.

    Next, index.html loads the generated JavaScript bundles. Execution starts from main.ts, which is the entry point of the Angular application.

    In main.ts, Angular bootstraps the application by initializing the framework and loading the root component (AppComponent or the root module in older versions).

    Angular then matches the root component’s selector with <app-root> in index.html, renders the component tree, and starts change detection.

    After this, the application becomes fully interactive and Angular takes over client-side routing and updates without full page reloads.
    