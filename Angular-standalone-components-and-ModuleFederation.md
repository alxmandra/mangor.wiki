In the official documentation of the AngularArchitects gurus, it is strongly recommended to [use Angular and its router to lazy load separately compiled and deployed microfrontends](https://www.angulararchitects.io/blog/the-microfrontend-revolution-part-2-module-federation-with-angular/).

But what if we want to use only one component or a few of them without the whole-blown functionality that a remote Angular peer provides?

Why do I need to pull whole jungles if I need only one banana?

The possible solution is to use [Angular Standalone components](https://angular.io/guide/standalone-components)

And yes, ModuleFederation declares framework-agnostic integration. So, let's experiment with React host and Angular remote.

Here we have the standalone component:
https://github.com/alxmandra/mangor/blob/main/authentication/src/app/input-user-data-form/input-user-data-form.component.ts

According to the Angular documentation
- it has *standalone: true* flag;
It has no module definition, but in the *imports: [ReactiveFormsModule, CommonModule, HttpClientModule]* section, we've declared everything that is required for the component's life cycle.
Additionally, in the constructor, we have [injection of our service](https://github.com/alxmandra/mangor/blob/main/authentication/src/app/input-user-data-form/input-user-data-form.component.ts#L31), which communicates with the back-end.

And yes, there are a few touches that are unusual in regular Angular development:
If you noticed, we need to worry about [changes detection](https://github.com/alxmandra/mangor/blob/main/authentication/src/app/input-user-data-form/input-user-data-form.component.ts#L73) which is usually done by the internal mechanism of Angular. But hey! We remember that our host might not be Angular at all, right? We will come back to Zone.js soon, but with just a few words.
For purposes of the normal compile flow, we can import the component to the app.module and add it to the routing. But, actually, it plays no major role since we have "standalone" in mind.

Now we are ready to publish our component. In the webpack.config, we have added a section for [module federation](https://github.com/alxmandra/mangor/blob/main/authentication/webpack.config.js#L33) with a couple of components that we want to expose.

Brief explanation: our angular server, during runtime, will publish and make available the file "remoteEntry.js", containing compiled code for our exposed components:

![remoteEntry](https://github.com/alxmandra/mangor/assets/22781341/5cf0541f-d81c-44f6-8edd-1c84499be2f4)

And we will be accessing those components on the host:
[in the config, as a way to communicate] (https://github.com/alxmandra/mangor/blob/main/web/craco.config.js#L23)

And in the code, when we'll be [explicitly using it](https://github.com/alxmandra/mangor/blob/main/web/src/components/foreign_modules/auth_from_angular.tsx#L3)