Create an Application class by deriving from AppBase. This will integrate dependecy injection (Autofac). Override `RegisterSharedTypes` method to register types defined in your shared library. Specify main page in `GetMainPage` method.

    public class App : AppBase
    {
        public App(Action<ContainerBuilder> registerPlatformSpecific) :
            base(registerPlatformSpecific)
        {

        }

        protected override void RegisterSharedTypes(ContainerBuilder builder)
        {
            builder.RegisterInstance(new MobileServiceClient(Constants.ApplicationURL));
            builder.RegisterType<LoginPage>().SingleInstance();
        }

        protected override Page GetMainPage()
        {
            return Container.Resolve<LoginPage>();
        }
    }

Register types defined in your platform specific projects using `registerPlatformSpecific` action. An example registers `IAuthenticationService` implementation which is specific for android.
 