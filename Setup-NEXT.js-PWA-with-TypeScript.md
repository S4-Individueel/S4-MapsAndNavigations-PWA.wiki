Welcome to the S4-MapsAndNavigations-PWA wiki!

First of all create a project using the following command:

```cmd
npx create-next-app --typescript app-name
```

Now we need to install the NEXT.js PWA package with the following command:

```cmd
npm i next-pwa 
```

After installing the package we need to configure the next.config.js file to the following:

```ts
const withPWA = require('next-pwa')({
  dest: 'public',
  dynamicStartUrl: true, // this is same as default value
})

module.exports = withPWA()
```

After configuring the next config file we need to create a manifest.json you can use some sites like [simicart](https://www.simicart.com/manifest-generator.html/). You need to fill in the fields and upload an icon. Once completed you can click the "generate manifest" button, drag those files into the "public" folder and rename the ``manifest.webmanifest`` -> ``manifest.json``.


The last thing to do is to add a link to the manifest in the "_document.tsx" file. Add the following code in the ``<Head></Head>`` tag:

```html
<link rel="manifest" href="/manifest.json" />
```

Now you can build your project with

```cmd
npm run build
```

And after this run it with

```cmd
npm run dev
```

Once it started it should display the install logo in the URL bar of the browser:

![image](https://user-images.githubusercontent.com/43666923/226553364-ca98870a-fc4c-4502-90b0-bb11763e1f96.png)

You now have a working NEXT.js PWA with TypeScript.

