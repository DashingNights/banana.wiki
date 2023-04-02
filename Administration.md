## Creating a New Article

To create a new article, follow these steps:

1. Make sure you are logged in as an admin user.
2. Click the "New Article" button on the homepage.
3. Fill out the required fields, including title, description, hashtags, and article content in markdown format.
4. Click the "Submit" button to create the new article.

## Editing an Existing Article

To edit an existing article, follow these steps:

1. Make sure you are logged in as an admin user.
2. Navigate to the article you wish to edit.
3. Click the "Edit" button located at the bottom of the article.
4. Make the desired changes to the article.
5. Click the "Save" button to save your changes.

## Deleting an Article

To delete an existing article, follow these steps:

1. Make sure you are logged in as an admin user.
2. Navigate to the article you wish to delete.
3. Click the "Delete" button located at the bottom of the article.
4. Confirm that you wish to delete the article.

# Adding New Users to the Banana Website

To add a new user to the Banana website, follow these steps:

1. Open the `User.js` file located in the `/models` directory.

2. Add a new user object to the `Users` object. The user object should contain the following properties:
   - `id`: a unique string that identifies the user.
   - `password`: a string that represents the user's password.
   - `isAdmin`: a boolean value that indicates whether the user has administrator privileges.

   For example, to add a user with the username "john" and password "password123" with no administrator privileges, you would add the following object to the `Users` object:
```
john: {
id: "john",
password: "password123",
isAdmin: false
}
```

3. Save the `User.js` file.

4. The new user can now log in to the website with their username and password.

Note: If you want to restrict certain pages or actions to only be accessible by users with administrator privileges, you will need to modify the `authMiddleware.js` file located in the `/middleware` directory. In this file, you can specify which routes require administrator privileges by passing the `isAdmin` parameter to the `authMiddleware` function.

Note: This guide assumes that you have a basic understanding of Node.js, Express.js, and MongoDB. If you are unfamiliar with these technologies, please consult the relevant documentation and tutorials before attempting to make changes to the Banana website.


