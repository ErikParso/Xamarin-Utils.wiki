Create your application class by deriving from AppBase. This will integrate dependecy injection (Autofac) in your Xamarin.Forms application.

`    public class App : AppBase`
    `{`
        `public App(Action<ContainerBuilder> registerPlatformSpecific) :`
            `base(registerPlatformSpecific)`
        `{`

        `}`

        `protected override void RegisterSharedTypes(ContainerBuilder builder)`
        `{`
            `//MobileServiceClient`
            `builder.RegisterInstance(new MobileServiceClient(Constants.ApplicationURL));`
            `//Pages`
            `builder.RegisterType<LoginPage>().SingleInstance();`
            `//ViewModels`

        `}`

        `protected override Page GetMainPage()`
        `{`
            `return Container.Resolve<LoginPage>();`
        `}`

    `}`