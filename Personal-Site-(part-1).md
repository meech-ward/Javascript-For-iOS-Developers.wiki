You are going to start setting up a personal website for yourself that you will use as a portfolio for your projects.

In this assignment, we will be setting up the basic structure in HTML then adding some style using CSS.

Use this [HTML & CSS cheat sheet](https://s3.amazonaws.com/thinkific/file_uploads/34662/attachments/5a8/900/ad6/html500-htmlsheet.pdf) as a reference throughout this assignment.

## Setup

* Create a new directory called `MyWebsite`.
* In that directory create a new file called `index.html`. This will be your homepage.
* Open `index.html` in your text editor and add the following boilerplate code:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <title>You Name</title>
</head>
<body>
  
</body>
</html>
```

* Update the text inside the `title` tag.

## Add main information

* Add `main` tags to your body of your `index.html` file. Add the following information inside the main tags:  
  - Your name inside an `h1` tag:  
```html
<h1>Sam Meech-Ward</h1>
```
  - Create an images folder in your website folder and add an image of yourself to that folder. For now you can add a placeholder image if you'd like [placeholder](https://render.bitstrips.com/v2/cpanel/7216901-284157536_1-s4-v1.png?transparent=1&palette=1). Add that image of yourself to the page using the `img` tag. :  
```html
<img src="images/my-image.jpeg" alt="My portrait">
```
  - An "About Me" header in an `h2` tag:  
```html
<h2>About Me</h2>
```
  - About me text in a `p` tag. For now you can add placeholder text if you would like [Hipster Ipsum](http://www.hipsum.co):
```html
<p>All about me...</p>
```

At this point, your body should look something like this:

```html
<body>
  <main>
	  <h1>Your Name</h1>
	  <img src="images/you.jpeg" alt="My portrait">
	  <h2>About Me</h2>
	  <p>All about me...</p>
  </main>
</body>
```

## Header and Navigation

* Create a new navigation bar inside the header of our page at the top of the page body. We are going to add links to different pages within our site:

```html
<header>
	<nav>
		<!-- Navigation Bar Content -->
	</nav>
</header>
```

* Now add links to different pages within our site. For now, we are going to add links to `index.html`, `projects.html`, and `contact.html`. Don't worry, we will setup these pages in a little bit, for now we're just focusing on the nav bar:

```html
<nav>
  <ul>
    <li><a href="index.html">About</a></li>
    <li><a href="projects.html">Projects</a></li>
    <li><a href="contact.html">Contact</a></li>
  </ul>
</nav>
```

> Note: We are using an unordered list here because it makes structural sense. To a browser or screen reader, this is just a list of links. We will make this look nice in CSS later on.

* Let's also add your h1 as part of the page navigation bar. Move your `h1` name tag above the first `ul` tag.

```html
<header>
    <nav>
      <h1>Your Name</h1>
      <ul>
```

## Set Up Other Pages

Now that we have a basic page structure, let's start adding more pages to our website.

* Create two new html files for the contact and projects pages.
* Add the html boilerplate code to these files and copy and paste the header from index.html into these files.
* Change the `title` tag in the header of these files to show what this file contains.
* Finally, add an `h2` under the `header` tag in these files to tell the user what the page is about.

Your projects page should look something like this:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <title>My Projects</title>
</head>
<body>

  <header>
    <nav>
      <h1>Your Name</h1>
      <ul>
        <li><a href="index.html">About</a></li>
        <li><a href="projects.html">Projects</a></li>
        <li><a href="contact.html">Contact</a></li>
      </ul>
    </nav>
  </header>

  <main>
	  <h2>Projects</h2>
  </main>
  
</body>
</html>
```

* In your browser, open up your `index.html` and start clicking the navigation bar links. You should be navigating between the three different pages.

## Add Some CSS

We've got a good basic structure at this point, but it looks like 💩. Let's change that by adding some CSS.

* Create a new folder called `css` inside your website folder.
* Create a new file inside this folder called `styles.css`.
* Link this css file to each of html files by adding the following line of code somewhere in the `head` of your html.

```html
<link href="css/styles.css" type="text/css" rel="stylesheet"/>
```

* Start adding some CSS rules to your `styles.css` to make your page look nicer. Here's something to get you started:

```css
body {
  font-family: sans-serif;
}

main {
  width: 70%;
  margin: 0 auto;
}

h2 {
  font-size: 24pt;
}

p {
  font-size: 16pt;
  line-height: 1.5em;
}
```

> Remember: You can add custom classes and ids to any element. You can even create `div` tags to group a section of elements for styling.
