
# Node.js introduction
Node.js is a back-end JavaScript runtime environment. It runs JavaScript outside of the browser. In this class, we use it to program our backend-server. As such, it is an alternative to platforms using PHP, Java or C# that you might already know. Node.js uses the V8 JavaScript engine, which is also used in the Chrome browser. Node.js uses an event-driven architecture with asynchronous I/O which is well suited for real-time applications, for example ones that use WebSockets.


# Your task
* Either work with me on one of the examples starting from the socket template or work through the socket.io tutorial (the chat example) at your own pace .
* Create your own experiment. You can start from one of the examples and adapt it (for example change animations or shapes) or start from scratch. Some ideas:
  * Implement a tic tac toe game.
  * Change the ripple examples and have a different colour and shapes for each client. Play with different animations.
  * Pass a ball from one device to the next.
  * Make the collaborative drawing really fancy. Add features such as colour selection, deletion, change of stroke size.

* **only focus I**: Learn about the event loop by either reading the article or watching the video below during the self-study time.
  * [Article: The Node.js event loop](https://nodejs.org/en/docs/guides/event-loop-timers-and-nexttick/). 
  * [Video: What the heck is the event loop anyway?](https://www.youtube.com/watch?v=8aGhZQkoFbQ). 

## Socket template
* Install node.js from https://nodejs.org/en
* Git clone the template from [this repository](https://github.com/digitalideation/studio_uxweb2_2024) and open it in your IDE (e.g. VS Code)
* Change into the directory of the socket template: `cd socket_template`.
* Install the dependencies: `npm install`
* Start the server: `node server.js`
* Open the app in the browser: `http://localhost:8080/`
* Open the console. You should see welcome message from the server
* Open the app in a second browser window or tab. The first window should display a message from the second window in its console.
* Stop the server with `crl + c`
* Create a new repository on Github (or wherever you host your git repos)
* Run the following commands to disconnect the template from the DI repo and push to your own repo
    ```
    git remote set-url origin https://github.com/your_user_name/your_repo_name.git
    git branch -M main
    git push -u origin main
    ```
* There are multiple templates in the same repository, alternatively you can also copy paste one of the templates and create a repository out of it.

![Screenshot of drawing example](/images/template.jpg)

## Collaborative drawing example
This examples uses an HTML canvas.
The code is in the sub-folder [canvas_example](https://github.com/digitalideation/studio_uxweb2_2024/tree/main/canvas_example)

![Screenshot of drawing example](/images/drawing.jpg)

## Ripple example
This example uses SVG and animations.
The code is in the sub-folder [ripple_example](https://github.com/digitalideation/studio_uxweb2_2024/tree/main/canvas_example)

![Screenshot of ripple example](/images/ripple.jpg)

## Chat example (official socket.io tutorial)
Work through the [socket.io tutorial](https://socket.io/docs/v4/tutorial/introduction) at your own pace. Chapter 9 is about scaling and already advanced, you don't need it for this class. You can still do it if you're interested. Once you have finished the tutorial, chose some tasks from the [Homework section](https://socket.io/docs/v4/tutorial/ending-notes#homework) and implement them.

# Resources
- [Socket.io tutorial](https://socket.io/docs/v4/tutorial/introduction)
- [Resource collection for SVG and CSS animations](https://github.com/digitalideation/studio_uxweb2_2024/wiki/css-animations-and-svg.md)

## Deep dives (targeted at focus I)
* [A comprehensive guide to learning Node.js](https://nodejs.org/en/learn/getting-started/introduction-to-nodejs)
