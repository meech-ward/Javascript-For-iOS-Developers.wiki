# Personal Website Part 2

Make sure you have completed part 1 of this assignment before continuing. You should have a basic personal website built. If you haven't you can use this template: <https://github.com/sam-meech-ward-lighthouse-labs/Personal-Website-Template>

We will be using Node.js to upload your personal site to Heroku and add some server side features like sending email.

## Setup a node project

## Steps

### Setup

* Create a new project/folder for this exercise.
* Navigate to that folder in terminal and type `npm init` to generate a new `package.json` file.
* Install express in this new project by calling `npm install express --save`. Check express is installed in your `node_modules/` subdirectory. 
* Create a new file called `index.js` and setup a simple express app:

```js
const express = require("express");

const app = express();
const port = process.env.PORT || 8080; // default port 8080

app.get("/", (req, res) => {
  res.send("Hello iOS Developers!");
});

app.listen(port, () => {
  console.log(`Example app listening on port ${port}!`);
});
```

* Add a start script to your `package.json` so you can run this file by calling `npm start`:

```js
"scripts": {
    "start": "node index.js",
 ```
 
* Call `npm start` and navigate to `localhost:8080` in your browser. You should see "Hello iOS Developers!" printed in your browser.
* `git commit` your work so far.

### Serving HTML

To serve static files such as images, CSS files, and JavaScript files, we can use the express.static function.

* Create a new directory named public in the root folder of your project.
* Add all the html, css, and javascript files to this folder.
* Add the following line of javascript to your app:

```js
app.use(express.static('public'));
```

* Now navigate to `localhost:8080` and you should be able to see your site as normal.

This looks and feels exactly the same as it did before we were using node. The main difference now is that we can put all of this code on a server, or push it to a service like heroku, and we'll be able to view our site on the internet.

### Using EJS

Serving static files is great, but we're not really taking advantage of our javascript backend. We are going to use something called Embedded Javascript (EJS) to dynamically generate our html files from javascript. EJS is a simple templating language that lets you generate HTML markup with plain JavaScript. 

* Import the EJS library by running the following command in terminal: 

```bash
npm install ejs --save
```

* Add the following line of code to your app to tell the Express app to use EJS as its templating engine. 

```js
app.set('view engine', 'ejs');
```

* Create a new directory called `views` inside your main project directory.
* Move all of your html files inside of `views` and change their extension from `.html` to `.ejs`. All html is valid ejs, so our html files are valid ejs files. 

> Note: Using a views directory for template files is such common practice that it is an Express convention. And because you're following convention, you can take advantage of an EJS shortcut: EJS automatically knows to look inside the views directory for template files, meaning you don't need to tell it where to find them.

Now that we're using ejs, our html files won't just show up anymore. We have to do a little extra work now, but trust me, it's worth it.

* Add the following block of code to your app to serve up the index page:

```js
app.get("/", (req, res) => {
  res.render("index");
});
```

Now when we make a request to `localhost:8080`, we should see our index page show up. However, all our links are broken. This is because the links are still making requests to the static html files that don't exist anymore. We need to serve the ejs files instead, and point the links to the routes that we specify.

* Create two more get routes for the contact and projects pages:


```js
app.get("/projects", (req, res) => {
  res.render("projects");
});

app.get("/contact", (req, res) => {
  res.render("contact");
});
```

Now you should be able to navigate to the following urls:

* `http://localhost:8080/`
* `http://localhost:8080/projects`
* `http://localhost:8080/contact`

But the links on the pages are still broken. This is because they are not making requests to these endpoints. We need to change the `a` tags in the nav bar to point to these new endpoints. But instead of changing the links in 3 different files, lets start utilizing EJS and only make the change in one place.

### EJS Partials

Partial templates, or partials, can keep our code DRY by avoiding repetition of elements on the same page (like list items) or across different pages (like headers or footers).

Even if page elements are never repeated, partials can be used to logically separate them from the other parts of their page, keeping templates from becoming too long and difficult to manage.

* Create a new directory called partials inside the views directory.
* Create a new file called `_header.ejs` inside the new partials directory.

> Notice that the name of this file starts with an underscore (_). This is to signify that it's a partial, in this case, a header partial.

* Copy the header html from your `index.ejs` file into your `_header.ejs` file. This is all the code inside the `header` tags, including the tags themselves:

```html
<header>
	...
</header>
```

* In your `index.ejs` file, replace the header html with the following line:

```ejs
<% include partials/_header %>
```

This tells the index file to load the contents of `_header.ejs`. Since we've put this in the exact same place that our header code was, there should be no visual difference when we re run our app.

> Note: This is the first real ejs code that we've seen so far. You will be able to tell that it's ejs by the use of <% %>

* Now replace the header html in contact and projects with the partial code.
* Try running the app in the browser again, notice that nothing has changed. We still haven't changed the links though, let's do that now.
* Navigate to the `_header.ejs` file and make the following replacements in the a tags:
 - `index.html` -> `/`
 - `contact.html` -> `/contact`
 - `projects.html` -> `/projects`
* Refresh your app and try using the navigation links. Everything should be working now.

By using a header partial, we managed to share html code between different files and we only had to update the navigation links in one place.

* Try reducing the amount of duplicate code even more by adding more partials.

### Submitting a form

* If don't already have a contact form on your contact page, add one now. You can use the following code:

```html
<form action="contact" method="POST">

    <input id="first_name" name="first_name" type="text">
    <label for="first_name">First Name</label>

    <input id="last_name" name="last_name" type="text">
    <label for="last_name">Last Name</label>
  
    <input id="email" name="email" type="email">
    <label for="email">Email</label>
 
    <input id="subject" name="subject" type="text">
    <label for="subject">Subject</label>

    <textarea id="message" name="message" class="materialize-textarea"></textarea>
    <label for="message">Message</label>

    <input id="submit" type="submit" value="Submit">

</form>
```

* If you do already have a contact form, add the action and method attributes to your form tag.

```html
<form action="contact" method="POST">
```

Now when the user clicks on the submit button, a `POST` request will be made to the `contact` endpoint on our server.

* Add a route for a post request to contact:

```js
app.post("/contact", (req, res) => {
  console.log("Submit Contact Form");
  res.render("contact");
});
```

* Run the app and submit the contact form. You should see "Submit Contact Form" logged to the console.

Now we just need to get the data that was submitted in the form so we can process it. In order to do this, we're going to use a library called `body-parser`. 

* Run `npm install body-parser --save` in terminal to install `body-parser`.
* Add the following code to your app:

```js
const bodyParser = require('body-parser');

...
const app = express();
app.use(bodyParser.urlencoded({ extended: true }));
```

The body-parser library will allow us to access POST request parameters, such as `req.body.email`. 

* Change your post contact function to print out the form parameters and try submitting the form again:

```js
app.post("/contact", (req, res) => {
  console.log(req.body);
  res.render("contact");
});
```

You should see a JSON dump in your console that looks something like this:

```js
{ first_name: 'first',
  last_name: 'last',
  email: 'email@mail.com',
  subject: 'subject',
  message: 'message\r\n' }
```

Now that we can see that data that is being passed to our server, let's do something with it.

### Nodemailer

In order to have this data emailed to us, we're going to use another package. I know, shocker right? The package we're going to use is called `nodemailer` and it will allow us to send an email to ourselves easily from a gmail account.

* Run `npm install nodemailer --save` in terminal to install `nodemailer`.
* Import `nodemailer` into your app:

```js
const nodeMailer = require('nodemailer');
```

The first thing we have to do is tell Nodemailer how it should emails. We have a lot of control here, but for simplicity we are just going to have it send an email using a gmail account. I suggest creating a new gmail account for this purely to use for nodemailer. I created a new email address called `samsemailhelper@gmail.com`. 

* Create a Nodemailer transporter object with the details of the gmail account nodemailer will use to send mail from:

```js
const transporter = nodeMailer.createTransport({
    service: 'Gmail',
    auth: {
        user: 'samsemailhelper@gmail.com', // Your email id
        pass: 'secretpassword' // Your password
    }
});
```

> Note: never ever ever ever commit any code that has a password in it. We will just test our code now then remove the password text once we know it works.


* Now setup an object that contains all the data that will be sent in the email:

```js
const mailOptions = {
    from: req.body.email, // sender address
    to: 'you@youremail.com', // list of receivers
    subject: req.body.subject, // Subject line
    text: `from:\n${req.body.first_name} ${req.body.last_name}\n\n\nmessage:\n${req.body.message}`
};
```

> Make sure to replace 'you@youremail.com' with your email address that you want the email to be sent to.

* Finally, we will tell nodemailer to send the email:

```js
transporter.sendMail(mailOptions, (error, info) => {
    if (error) {
        console.log(error);
    } else {
        console.log('Message sent: ' + info.response);
    };
});
```

Your post contact route should look something like this:

```js
app.post("/contact", (req, res) => {
  const transporter = nodeMailer.createTransport({
    service: 'Gmail',
    auth: {
      user: 'samsemailhelper@gmail.com', // Your email id
      pass: 'secret' // Your password
    }
  });

  const mailOptions = {
    from: req.body.email, // sender address
    to: 'sam@meech-ward.me', // list of receivers
    subject: req.body.subject, // Subject line
    text: `from:\n${req.body.first_name} ${req.body.last_name}\n\n\nmessage:\n${req.body.message}`
  };

  transporter.sendMail(mailOptions, (error, info) => {
    if (error) {
      console.log(error);
    } else {
      console.log('Message sent: ' + info.response);
    };
  });
});
```

Try running the app and submitting a message through the contact form. Hopefully the message sends correctly, but you'll notice that the page never stops loading. This is because we're not loading rendering any html in this method. Let's change that, by displaying a success or error message to the user after they submit the contact form.

### The E in EJS

* Create a new view in the `views` folder called `contact-message.ejs`
* After nodemailer tries to send the email, render this view:

```js
transporter.sendMail(mailOptions, (error, info) => {
    if (error) {
        console.log(error);
        res.render("contact-message", {message: "Error sending email"});
    } else {
        console.log('Message sent: ' + info.response);
        res.render("contact-message", {message: "Your message was sent"});
    };
});
```

This time when we render the view, we are passing in a javascript object. In this case our object contains a success or error message, but really it could contain anything.

* Head over to your `contact-message.ejs` page and add all the boilerplate, header, and footer code to make it look like the other pages. Just leave the `main` blank.
* In the main section, add the following code:

```js
<main>
	<p><%= message %></p>
</main>
```

`<%= message %>` will print out the value of message that was passed into this file.

* Now re run the app and try sending an email. You should get redirected to the new message page.

### Environment Variables

Environment variables are variables that exists on the computer itself, not in our app. Our app can access these variables, but they can be different between different computers, or in our case, servers. We can use Environment variables to store sensitive information that we want our code to have access to but we don't want to have hard coded in our app.

It's time to upload our app to heroku, but before we do, we need to replace the sensitive password with an environment variable.

* Replace your email password for nodemailer with the following code:

```js
pass: process.env.EMAIL_PASSWORD
```

* Now commit and push your code to github, so we can put it on heroku.
* Create a new heroku app.
* Navigate to the settings tab.
* Click on the `Reveal Config Vars` button.
* Add `EMAIL_PASSWORD` for the key, and the email password as the value.
* Click `Add`.
* Go to the deploy tab and deploy your app from github.

Now test your app. Everything should be working.
 
## Links

* EJS: <http://ejs.co/>