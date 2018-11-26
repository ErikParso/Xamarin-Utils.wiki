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

Register types defined in your platform specific projects using `registerPlatformSpecific` action. An example registers Android implementation of `IAuthenticationService`.

    [Activity(Theme = "@style/AppTheme", ConfigurationChanges = ConfigChanges.ScreenSize | ConfigChanges.Orientation)]
	public class MainActivity : FormsApplicationActivity
	{
        protected override void OnCreate (Bundle bundle)
		{
			base.OnCreate (bundle);
			CurrentPlatform.Init();
			Forms.Init (this, bundle);

            App app = new App(RegisterPlatfirmSpecific);
            LoadApplication (app);
		}

        private void RegisterPlatfirmSpecific(ContainerBuilder builder)
        {
            builder.RegisterType<AuthenticationService>().As<IAuthenticationService>()
                .WithParameter(new TypedParameter(typeof(Android.Content.Context), this))
                .WithParameter("uriScheme", "balanse")
                .WithParameter("accountStorePassword", "1234")
                .WithParameter("authControllerName", "Auth")
                .SingleInstance();
        }
    }