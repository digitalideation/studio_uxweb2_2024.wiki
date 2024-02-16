# Deploying your application to Render

1. Sign up with [Render](https://render.com/)
2. Create a new deployment of type WebService
   ![Render dialog for new deployments](files/render-new.png)
3. Connect your Github account and choose your respository
   ![Render dialog for choosing the repository](files/render-github.png)
4. Give your project a new and configure the start command to be `node server.js` (or whatever you use to start your server). Make sure you choose the free tier for deployment to avoid costs. If your project is in sub-folder, you need to specify the Root Directory.
   ![Render dialog for configuring deployments](files/render-config.png)
