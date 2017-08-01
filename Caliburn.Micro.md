## Setting UP
* File > New Project > New WPF Application.
* Add nuget package Caliburn.Micro.
* Delete MainWindow.xaml.
* Create the Views and ViewModels folders.
* Add new class MainShellViewModel(inherit from "Screen") to the ViewModels folder.
* Add new window MainShellView to the Views folder.
* Add new class Bootstrapper to the root folder.
```cs
    //Bootstrapper.cs
    class Bootstrapper : BootstrapperBase
    {
        private SimpleContainer container;

        public Bootstrapper()
        {
            Initialize();
        }

        protected override void Configure()
        {
            container = new SimpleContainer();
            container.Instance(container);

            container
                .Singleton<IWindowManager, WindowManager>()
                .Singleton<IEventAggregator, EventAggregator>();
            
            container
                .PerRequest<MainShellViewModel>();
                /*.PerRequest<OtherShellViewModel>(); //Other viewmodels*/
        }

        protected override void OnStartup(object sender, StartupEventArgs e)
        {
            DisplayRootViewFor<MainShellViewModel>();
        }

        protected override object GetInstance(Type service, string key)
        {
            return container.GetInstance(service, key);
        }

        protected override IEnumerable<object> GetAllInstances(Type service)
        {
            return container.GetAllInstances(service);
        }

        protected override void BuildUp(object instance)
        {
            container.BuildUp(instance);
        }

        protected override void OnUnhandledException(object sender, DispatcherUnhandledExceptionEventArgs e)
        {
            e.Handled = false;
            MessageBox.Show(e.Exception.Message, "An error has occurred", MessageBoxButton.OK);
        }
    }
```
* Remove StartupUri from the Application element in App.xaml.
* Add Bootstrapper as a resource
```xaml
    <!-- App.xaml -->
    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <ResourceDictionary>
                    <local:Bootstrapper x:Key="Bootstrapper" />
                </ResourceDictionary>
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
```
## Add Fody injections for PropertyChanged
* Install PropertyChanged.Fody from nuget
```xml
<!-- FodyWeavers.xml -->
<Weavers>
  <PropertyChanged EventInvokerNames="NotifyOfPropertyChange" />
</Weavers>
```
* Add "[AddINotifyPropertyChangedInterface]" attribute to VM classes

## Open new window
```cs
container.GetInstance<IWindowManager>().ShowWindow(container.GetInstance<OtherViewModel>());
```
## Binding events
```xaml
<Window cal:Message.Attach="[Event StateChanged] = [Action WindowStateChanged(WindowState)]" >
```