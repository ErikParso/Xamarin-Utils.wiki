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

Register types defined in your platform specific projects. Define `registerPlatformSpecific` action when creating an instance of Application.

    public class MainActivity : FormsApplicationActivity
    {
        protected override void OnCreate(Bundle bundle)
        {
            ...
            App app = new App(RegisterPlatfirmSpecific);
            LoadApplication(app);
        }

        private void RegisterPlatfirmSpecific(ContainerBuilder builder)
        {
            //Register android specific types there.
        }
    }