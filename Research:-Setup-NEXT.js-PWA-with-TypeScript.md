# Welcome to the Setup NEXT.js PWA with TypeScript research!

## Why am I working on this project?
For more school education I choose as specialization the "Smart mobile" route. In this semester we need create one individual project per 4 weeks so one Android, one IOS and one PWA / hybrid app. To determine the project case when spun a wheel with numbers on it and the number was a project we needed to make.

After I spun the wheel to determine a project I got the maps and navigations case. But as the teacher thought this was to easy for me I needed to spin the wheel again to make a combined project of two tech cases. I am firstly going to start making the maps and navigation and after that I will make another repository for the second project (AI chat bot). Finally I will combine these two projects to make one where I combine the two tech cases.

## What is the project I will be working on in this repo?
In this repository I will be working on the first tech case I got: "Maps And Navigations". The app will have the following requirements:
* Needs to be a PWA
* Displays and interactive map
* Shows custom markers on the map for specific locations
* The user's location should be visible on the map
* Navigate to a specific location
* Look up information about locations, based on a text search (geocoding)

## Where do I start?
Ofcourse the first thing I will need to do is setup a PWA. In this research I will research how to do this for a NEXT.js project using TypeScript. After I setup the PWA I am going to look into what I will be using for the Maps API and writing a research on how to implement this API in NEXT.js.

# Research

## What is a PWA?
A PWA or progressive web app, is a type of application software delivered through the web, built with common web technologies like HTML, CSS, JavaScript or even frameworks like React, Angular, Vue etc. A PWA is basically a website that is installable on your device as separate app. Since it is an website and not an app it does not need to go trough some of the difficulties of uploading an app in the Google play store or Apple store. An PWA can have different modes depending on what the company decided, it is possible to completely remove the URL bar but it also can be shown.

### Source(s):
* https://en.wikipedia.org/wiki/Progressive_web_app
* https://www.techtarget.com/whatis/definition/progressive-web-app-PWA

## How to setup a PWA in NEXT.js using TypeScript?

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
### Source(s):
* https://dev.to/dalcio/building-a-pwa-with-nextjs-and-typescript-4kf3
* https://github.com/shadowwalker/next-pwa

## Result

Once it started it should display the install logo in the URL bar of the browser:

![image](https://user-images.githubusercontent.com/43666923/226553364-ca98870a-fc4c-4502-90b0-bb11763e1f96.png)

You now have a working NEXT.js PWA with TypeScript.

## Conclusion
In conclusion, this research focused on setting up a PWA using NEXT.js with TypeScript, as part of a school project to develop a maps and navigation app. The research outlined the steps to set up a PWA using NEXT.js and discussed the benefits of PWAs. The final result was a working PWA with a visible install logo in the URL bar of the browser. Overall, this research provides a useful guide for developers looking to set up a PWA using NEXT.js and TypeScript.

## Advice
My advice would be to continue exploring the possibilities of PWAs, as they offer a lot of benefits over traditional apps. PWAs are lightweight, fast, and easy to install, and they can work offline and provide a seamless user experience. They are also easier to maintain than native apps since they are built using common web technologies. By building PWAs, you can reach a wider audience, regardless of the user's device or platform, and provide a better user experience. So, I would encourage you to keep learning and experimenting with PWAs, as they represent the future of app development.