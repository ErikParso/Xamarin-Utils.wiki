# Xamarin.Forms.Utils
Utilities for your shared library with autofac integration, lot of handy controls, helpers and services. Reference this library in your shared Xamarin.Forms project.

* **AppBase** - Base application class with dependency injection integration (Autofac). Derive this class in your shared Xamarin.Forms project and register your types in `RegisterSharedTypes` method. Use `registerPlatformSpecificTypes` factory function to register types in your platform specific project. You can use `AppBase.CurrentAppContainer` static to access registered types.

* **ValidatableObject<T>** - Allows to define validation rules for properties. Wrap property in this class and bind to `Value`, `ValidationResult` and `Erors` collection. Call `Validate()` to check up registered validation rules. Use predefined validation rules or create your own.

* **LoginControl** - Control for authentication using Google, Facebook or custom provider. `IAuthenticationService` must be registered in your current application. Register your own implementation or use `AuthenticationService` from Xamarin.Android.Utils library.