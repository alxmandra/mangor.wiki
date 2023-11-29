In the previous article, we learned about creating and exposing [Angular Standalone Components](https://github.com/alxmandra/mangor/wiki/Angular-standalone-components-and-ModuleFederation) through the Webpak ModuleFederation plugin.

Let's dive into consumption details on the React side.

The first step is to declare in the Module Federation path to the remote entry definition. Basically, it is a named address pointing to the server where our "foreign component factory" is located.

![React-webpack](https://github.com/alxmandra/mangor/assets/22781341/6e0e85d6-3e94-4096-a557-1edd225b5db5)

As you've noticed, in the *shared* section, we have defined (and installed in the React application) Angular core dependencies. We'll be providing whole hospitality services to our foreign ~friends~ components in our friendly React universe.

For each "foreign" component, to make them as "usually reusable", we've declared [wrappers](https://github.com/alxmandra/mangor/blob/main/web/src/components/foreign_modules/auth_from_angular.tsx), which we'll be calling as regular React components down in the code.

We are now moving to the React-Angular adaptor.

[Reactify](https://github.com/alxmandra/mangor/blob/main/web/src/utils/reactify/reactify.tsx) - it is a React component, mixing Angular essentials into React

In a couple words, it creates the ["sandbox Angular"](https://github.com/alxmandra/mangor/blob/main/web/src/utils/reactify/reactify.tsx#L20) application - to supply all required browser's gears to the Angular's component, and after in the Angular's "application's bubble" [creates React-managed component](https://github.com/alxmandra/mangor/blob/main/web/src/utils/reactify/reactify.tsx#L28) itself.

BTW, since we are using TypeScript for our development, don't forget to declare foreign modules in any d.ts definition of your application.

![ftypes](https://github.com/alxmandra/mangor/assets/22781341/6249b63e-9fd8-4b5b-abe9-bc068ed953f7)

And now it is time to use the component!

Let me briefly introduce the intention of the micro-UI in the concept of this particular application.
Each isolated UI has its own responsibility. The remote Angular repository is responsible for providing functionality (including front-end components) for users orchestration. Thus, we'll be observing the login/registration component, embedded from the Angular codebase into the React Host application.

![login](https://github.com/alxmandra/mangor/assets/22781341/4d8a2d5c-66f3-415e-b15b-978694073c11)

As you can see, once the dialog for authentication is invoked, we are lazy-loading our "wrapper" react component, which in its context instantiates the Angular fellow:
![Screenshot at 2023-11-24 19-39-25](https://github.com/alxmandra/mangor/assets/22781341/a69056ba-9b34-4b9f-bda5-a8ec261997bf)