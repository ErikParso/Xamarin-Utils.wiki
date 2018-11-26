# Xamarin.Forms.Utils
Utilities for your shared library with autofac integration, lot of handy controls, helpers and services. Reference this library in your shared Xamarin.Forms project.

* **AppBase** - Base application class with dependency injection integration (Autofac). Derive this class in your shared Xamarin.Forms project and register your types in `RegisterSharedTypes` method. Use `registerPlatformSpecificTypes` factory function to register types in your platform specific project. Implement `GetMainPage` to specify your main page. You can use `AppBase.CurrentAppContainer` static to access registered types.

* **LoginControl** - Control you can use for authentication using Google, Facebook or custom provider.