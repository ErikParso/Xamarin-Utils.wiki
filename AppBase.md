Create your application class by deriving from AppBase. This will integrate dependecy injection (Autofac) in your Xamarin.Forms application.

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