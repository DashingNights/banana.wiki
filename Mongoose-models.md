# How article.js works in the 'banana' project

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
