## Your task (optional, but recommended)
* Deploy your application to the cloud. You can use one of the options below or propose an alternative.

Accessing most sensor APIs or the camera requires that your web application is served over HTTPS. There are multiple ways to deploy your web application so that it has HTTPS. A popular choice for static web site is Netlify. However, Netlify can only serve static resources (HTML, JS) or run severless functions. Which means it can not run your back-end Node.js server. In this class, I propose the following two options to choose from:

### Option 1: Heroku or Render
An easy way to deploy a Node.js application to the cloud is using a service such as [Heroku](https://www.heroku.com/) or [Render](https://render.com/). Heroku and Render fall into the Platform-as-a-service model. You don't have to install or maintain Node.js, you only have to specify the version you want to use. You get HTTPS out of the box with a URL in the Heroku or Render domain. I recommend this approach, if you want to focus on the development of your application instead of administrating your infrastructure. Follow [the instructions for working with Render](Deploying-with-Render)

### Option 2: Docker, NGINX, Let's Encrypt
A more complex approach is to use an Infrastructure-as-a-service provider (such as AWS EC2, Digital Ocean, Google Compute Engine) and Docker to deploy our application. To get HTTPS, you can use NGINX and Let's Encrypt. I recommend this approach if you want to learn more about cloud deployment and infrastructure. This approach requires that you register a domain name (or I can give one from my own domain). In this approach, you will use the Linux command line and SSH. Follow [the instructions for working with the Google Cloud](Google-Cloud-setup).

## Resources
For Heroku and Render
* [Deploying Node.js Apps on Heroku](https://devcenter.heroku.com/articles/deploying-nodejs)
* [Deploying Node.js Express apps on Render](https://render.com/docs/deploy-node-express-app)

For Docker etc.
* [Docker Tutorial](https://docs.docker.com/get-started/).
* [Docker Compose Tutorial](https://docs.docker.com/compose/gettingstarted/)
* [Let's encrypt](https://letsencrypt.org/)
* [OpenSSL](https://www.openssl.org/)
* [Linux command line cheatsheet](https://cheatography.com/davechild/cheat-sheets/linux-command-line/)
* [Putty: SSH client for Windows](https://www.putty.org/)
* [SSH with VS Code](https://code.visualstudio.com/docs/remote/ssh)
* [Tutorial: how to build a Node.js application with Docker](https://www.digitalocean.com/community/tutorials/how-to-build-a-node-js-application-with-docker)
* **[Tutorial: How To Secure a Containerized Node.js Application with Nginx, Let's Encrypt, and Docker Compose](https://www.digitalocean.com/community/tutorials/how-to-secure-a-containerized-node-js-application-with-nginx-let-s-encrypt-and-docker-compose?)**
* [Why should I use a Reverse Proxy if Node.js is Production-Ready?](https://medium.com/intrinsic-blog/why-should-i-use-a-reverse-proxy-if-node-js-is-production-ready-5a079408b2ca)


## Cost
Cloud services can quickly add up. If you use a credit card, keep a close eye on the cost. Cloud services sometimes offer free tiers for hobby projects without requiring credit cards. This year we have credit for the Google cloud through their education program. Through [Github for education](https://education.github.com/pack) you can also get credit for various services, including domain names and cloud hosting (Heroku, Digital Ocean). HSLU used to have its own cloud resources that you could get for free for university projects (Enterprise lab). However, it was hacked they stopped it. They are currently working on a new solution (https://labservices.ch/).