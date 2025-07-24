If you'd like to set this project up for your own domains, you'll first need a PostgreSQL server set up, secured, and ready to take remote connections. The rest of the things we'll need, we'll go through step by step. This guide will go through the following:

- Creating an application in the Discord Developer Portal
- Deploying this project to Vercel
- Importing domains to Vercel
- Configuring bluesky-handles-kiosk to work with your domains

## Creating an application in the Discord Developer Portal

You'll need to create an application in the Discord Developer Portal so we can let users their Discord accounts to sign in. Visit https://discord.com/developers/applications and click "New Application" at the top right. Give it a name (keeping in mind that users logging in will see it) and assign in under a team if you're in an organization. Once created, you'll be taken to a new screen where you can give your application an icon if you'd like (which users will also see). There is a premade [`./icon.png`](https://github.com/zyplos/bluesky-handles-kiosk/blob/main/icon.png) if you'd like to use that.

Click **OAuth** on the sidebar. Note down the **Client ID** somewhere. Under **Client Secret**, click "Reset Secret" to generate a new client secret. Note it down, you won't be able to see it again!

Scroll down to the Redirects section. Click "Add Redirect" and enter `https://<the domain you're deploying>/api/auth/callback/discord` in the textbox that appears. (if you'd like to run this project locally, add `http://localhost:3000/api/auth/callback/discord` to the list as well). Click the "Save Changes" button toward the bottom right. You should see something like this:

![Discord Developer Portal showing redirects configured correctly](https://github.com/user-attachments/assets/e202105d-d27a-46af-a6db-9ca64bf32c24)

> [!NOTE]
> You don't have to use Discord for user sign ins. This project uses Auth.js, letting you use Google, GitHub, and many more OAuth providers. You can also restrict user sign ins to just people in your organization. Refer to the [OAuth Providers](https://authjs.dev/getting-started/authentication/oauth) and [Restricting user access to the app](https://authjs.dev/guides/restricting-user-access) pages on the Auth.js site if you'd like to learn more. You can find this project's Auth.js config in [`./internals/auth.ts`](https://github.com/zyplos/bluesky-handles-kiosk/blob/main/internals/auth.ts).

## Deploying this project to Vercel

For easy setup, this project was made to be deployed on Vercel. You can quickly clone this repo and deploy it on Vercel by visiting this link: https://vercel.com/new/clone?repository-url=https://github.com/zyplos/bluesky-handles-kiosk

You'll be asked to create a new git repository for your deployment. This will be useful if you'd like to customize the look of this project later. Give your new repo a descriptive name and choose a Vercel Team to deploy the project under. Click "Create" and you should see Vercel start to build and deploy the project. Once Vercel's done, you should see a preview of the site. It should show "not configured!" as we haven't configured the project yet. Before we do, we'll need to add the custom domains we want to our Vercel project.

![a successfully created Vercel deployment](https://github.com/user-attachments/assets/3067b988-b48a-4163-bb5c-548910769866)

## Importing domains to Vercel

If you're still on the previous page, click "Add Domain" to be taken to the domains your Vercel deployment is associated with.