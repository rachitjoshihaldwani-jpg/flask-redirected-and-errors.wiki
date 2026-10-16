# Introduction to Flask Redirects and Errors

Flask is a lightweight Python web framework used to build websites and web applications. Two important features of Flask are URL redirection and error handling.

Redirection allows an application to send users from one URL to another. Error handling helps developers manage problems such as missing pages, unauthorized access, and unexpected application failures.

Flask provides built-in functions such as redirect() and abort() to manage these situations. Developers can also create custom error handlers to display helpful messages instead of generic error pages.

**What Is Redirect in Flask?**

A [redirect in Flask](https://www.tpointtech.com/flask-redirect-and-errors) sends the browser to another URL. It is commonly used after a form submission, after a successful login, or when a page has moved to a different location.

Flask provides the redirect() function for this purpose. The url_for() function can generate a URL from a view function's endpoint name, making redirects easier to maintain when routes change. 

Syntax of redirect()

redirect(location, code=302)

Here:

location specifies the destination URL.

code specifies the HTTP redirect status code. The default is 302, which indicates a temporary redirect.

Example of Redirect in Flask

The following example redirects users from the home page to the about page.

from flask import Flask, redirect, url_for

app = Flask(__name__)

@app.route('/')
def home():
    return redirect(url_for('about'))

@app.route('/about')
def about():
    return "Welcome to the About Page!"

if __name__ == '__main__':
    app.run(debug=True)

Output:

When a user visits http://127.0.0.1:5000/, Flask redirects the browser to /about, where the following message appears:

Welcome to the About Page!

In this example, redirect() sends the redirect response, while url_for('about') generates the URL associated with the about() function.

**What Is Error Handling in Flask?**

Error handling is the process of managing problems that occur while a web application processes a request.

For example, a user might visit a page that does not exist, attempt to access a restricted resource, or encounter a server-side problem.

Flask provides the abort() function to raise an HTTP error and the errorhandler() decorator to define custom responses for specific errors. 

Using the abort() Function in Flask

The abort() function stops normal request processing and raises an HTTP error with the specified status code.

Syntax

abort(code)

Here, code is an HTTP status code such as 400, 403, or 404.

Example of abort()

from flask import Flask, abort

app = Flask(__name__)

@app.route('/admin')
def admin():
    abort(403)

if __name__ == '__main__':
    app.run(debug=True)

Output: Visiting /admin produces a 403 Forbidden error response.

The 403 status indicates that access to the requested resource is forbidden. In a real application, access should be checked using an appropriate authentication and authorization mechanism rather than relying on the error code alone.

**Creating a Custom 404 Error Page**

Flask allows developers to replace the default error response with a custom page. For example, you can display a friendly message when a user visits an invalid URL.

Example

from flask import Flask, render_template

app = Flask(__name__)

@app.errorhandler(404)
def page_not_found(error):
    return render_template('404.html'), 404

if __name__ == '__main__':
    app.run(debug=True)

Create a file named 404.html inside the templates directory.

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Page Not Found</title>
</head>
<body>
    <h1>404 - Page Not Found</h1>
    <p>Sorry, the page you are looking for does not exist.</p>
    <a href="/">Return to Home</a>
</body>
</html>

When a user visits a URL that does not match a registered route, Flask displays the custom page and returns the correct 404 status code.

**Handling 500 Internal Server Errors**

A 500 Internal Server Error indicates that the application encountered an unexpected server-side problem.

You can register a custom handler to display a user-friendly message.

from flask import Flask, render_template

app = Flask(__name__)

@app.errorhandler(500)
def internal_server_error(error):
    return render_template('500.html'), 500

if __name__ == '__main__':
    app.run(debug=True)

Create a 500.html file inside the templates directory with a suitable message:

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Server Error</title>
</head>
<body>
    <h1>500 - Internal Server Error</h1>
    <p>Something went wrong. Please try again later.</p>
    <a href="/">Return to Home</a>
</body>
</html>

The handler provides a more helpful response when Flask processes a 500 error. During development, investigate the underlying exception using logs and debugging tools. In production, avoid exposing sensitive technical details to users. 

**Conclusion**

Flask redirect and error handling features help developers manage navigation and respond to problems in web applications. The redirect() and url_for() functions simplify navigation, while abort() and errorhandler() make it easier to handle HTTP errors and display custom pages.

By applying appropriate status codes, validating requests, and following security best practices, developers can create more reliable Flask applications.

Explore more Python and Flask tutorials on TPointTech to strengthen your web development skills.
