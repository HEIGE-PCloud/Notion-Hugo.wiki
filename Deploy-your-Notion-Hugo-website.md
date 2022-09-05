Because Hugo renders static websites, you can host your new Hugo website virtually anywhere.

## Deploy to Cloudflare Pages

Deploy your site to Pages by logging in to the **[Cloudflare dashboard](https://dash.cloudflare.com) > Account Home > Pages** and selecting **Create a project**. Select the new GitHub repository that you created and, in the **Set up builds and deployments** section, provide the following information:

Configuration option | Value
-- | --
Production branch | `main`
Build command | `npm install; npm start; hugo -b $CF_PAGES_URL`
Build directory | `public`

After completing configuration, click the Save and Deploy button. You should see Cloudflare Pages installing Hugo and your project dependencies, and building your site, before deploying it.

Then go to your **Pages project > Settings > Environment**, provide the following for both the Preview and the Production environment:

Variable name | Value
-- | --
HUGO_VERSION | `0.102.3`
NODE_VERSION | `16.17.0`
NOTION_TOKEN | `secret_xxxxxxxxxxxxxxxxxxxxxxxxxxxx`

The latest release of Hugo is recommended, you can check the version [here](https://github.com/gohugoio/hugo/releases). Node version 14+ is required.

All images and files from Notion will [expire in one hour](https://developers.notion.com/reference/file-object#files-uploaded-to-notion-objects), so it is recommended to redeploy your website every hour to make sure all assets are loaded. Go to your **Pages project > Settings > Builds and deployments**, add a new deploy hook. Copy the URL of your deploy hook, then visit the GitHub repository of your project, go to **Settings > Secrets > Actions**, add a new secret called `CLOUDFLARE_PAGES_DEPLOY_HOOK`, paste the URL as the secret. Now, when the CD workflow runs every hour, it will trigger a build in Cloudflare Pages as well.

Please refer to [Cloudflare Pages documentation](https://developers.cloudflare.com/pages/) for more information.

## Deploy to Vercel

- [Deploy to Vercel](https://vercel.com/guides/deploying-hugo-with-vercel)

## Deploy to Netlify

- [Deploy to Netlify](https://docs.netlify.com/integrations/frameworks/hugo/)

## More deploy options

- [More deploy options](https://gohugo.io/hosting-and-deployment/)