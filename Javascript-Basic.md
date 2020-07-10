Welcome to the learn-javascript wiki!

Well, Javascript is fun! It helps animate and automate some stuff on the web, the HTML!

Let's log 'hello world' to console: console.log('hello world'); 
or print to the web: document.write('hello world'); // don't forget to end statement with semi-colon ";"

What I have just mentioned is used to put inside <script> go here </script> somewhere inside HTML <head>...</head> or at the end just inside <body>...</body>.

Say we have HTML file named: index.html

`<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JavaScript Basic</title>
</head>

<body>
    <div class="row">
        <div class="col-md-12">
            <p>Some HTML stuff</p>
        </div>
    </div>

    <script>
        document.write('hello world');
    </script>
</body>
</html>`

You should see below stuff on your web browser if you open index.html file.
_Some HTML stuff_
_hello world_
