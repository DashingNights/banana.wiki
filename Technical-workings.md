# How data saving works in the 'banana' project

The `article.js` file is a module that defines the `articleSchema` for creating new articles in the 'banana' project. It uses `mongoose` for defining the schema and `marked` and `slugify` for processing the markdown content and generating a slug for each article respectively.

Here is a breakdown of the different parts of the `articleSchema`:

- `title`: A required string that represents the title of the article.
- `description`: An optional string that represents the description of the article.
- `author`: A string that represents the author of the article. The default value is set to 'Anonymous'.
- `hashtags`: A string that represents the hashtags used in the article. The default value is '#KnowYourThing' and it is required.
- `markdown`: A required string that represents the content of the article in markdown format.
- `createdAt`: A date value that represents the date and time the article was created. The default value is set to the current date and time.
- `slug`: A required string that represents a unique slug for the article. It is generated from the `title` using `slugify`.
- `sanitizedHtml`: A required string that represents the HTML content of the article. It is generated from the `markdown` using `marked` and sanitized using `dompurify`.

The `articleSchema` also has a `pre` hook that runs before validation to generate the `slug` and `sanitizedHtml` properties.

Overall, the `article.js` file defines the structure and behavior of articles in the 'banana' project.

# Overview of how Routes are handled in the 'banana' Project

The `/routes/articles.js` file is responsible for handling requests related to articles in the 'banana' project.

## Endpoints

The file defines the following endpoints:

### GET /articles/new

- This endpoint renders the `new-article` view, which allows users to create a new article.

### GET /articles/:slug

- This endpoint retrieves a specific article by its `slug` and renders the `article` view, which displays the article's title, author, and content.

### GET /articles/:slug/edit

- This endpoint retrieves a specific article by its `slug` and renders the `edit-article` view, which allows users to edit the article's title, description, and content.

### POST /articles

- This endpoint creates a new article in the database based on the data submitted in the request's body.

### PUT /articles/:slug

- This endpoint updates an existing article in the database based on the data submitted in the request's body and the `slug` parameter in the request's URL.

### DELETE /articles/:slug

- This endpoint deletes an existing article from the database based on the `slug` parameter in the request's URL.

## Middleware

The `/routes/articles.js` file also uses the following middleware:

### requireAuth

- This middleware checks if a user is authenticated by verifying the JWT token stored in the request's cookies. If the user is authenticated, the middleware calls the `next()` function to allow the request to continue processing. If the user is not authenticated, the middleware redirects the user to the login page.

### authMiddleware

- This middleware checks if a user is authenticated and has admin privileges by verifying the JWT token stored in the request's cookies and comparing the user's ID to the ID of an admin user defined in the project's `User` model. If the user is authenticated and has admin privileges, the middleware sets the `req.isAdmin` property to `true` and calls the `next()` function to allow the request to continue processing. If the user is not authenticated or does not have admin privileges, the middleware redirects the user to the login page or the admin view, depending on the request's intended destination.

## The Manifest File and Its Purposes

The manifest file is a JSON file called `manifest.json` that provides important information about a Progressive Web App (PWA). It includes metadata about the app, such as its name, short name, icon, and start URL.

The main purposes of the manifest file are:

- To provide a way for users to add the PWA to their home screen.
- To allow the browser to launch the PWA in a standalone window without the browser's address bar.
- To provide metadata to search engines and app stores.
- To improve the overall user experience of the PWA.

The manifest file is typically included in the root directory of a PWA and is referenced in the HTML document with the `link` tag.

Here is an example of a basic `manifest.json` file:

```
{ 

  "name": "CollegeInsider Build 2", 

  "short_name": "Insider", 

  "start_url": "http://0.0.0.0:1234", <- Change the url

  "display": "standalone", 

  "icons": [{ 

    "src": "https://subject.hkugac.edu.hk/newsletter/images/logo.jpg", <- Change the image

    "sizes": "512x512", 

    "type": "image/png" 

  }] 

}

```
In this example, the `name` and `short_name` properties provide the name of the PWA, while the `start_url` property specifies the URL that the PWA should open to when launched. The `display` property is set to `standalone`, which means that the PWA will be launched in a standalone window without the browser's address bar. Finally, the `icons` array specifies an icon for the PWA that will be used on the user's home screen.
