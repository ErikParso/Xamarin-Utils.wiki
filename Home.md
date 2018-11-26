Utilities and helpers for Xamarin.Forms with Autofac integration.

* **AppBase** - Base application class with dependency injection integration (Autofac). Derive this class in your platform independent project and register your types using `RegisterSharedTypes` method. Use `registerPlatformSpecificTypes` factory function to register types in your platform specific project. Implement `GetMainPage` to specify your main page. You can use `AppBase.CurrentAppContainer` static to access registered types (i.e. your registered startup page)

* **LoginControl** - Handy login control you can use for custom authentication or authentication using Google or Facebook provider. 