```
//The Blank Application template is documented at
//http://go.microsoft.com/fwlink/?LinkId=234227.

namespace SplitTheTab
{
    /// <summary>
    /// Provides application-specific behavior to
    /// the default Application class.
    /// </summary>
    public sealed partial class App : Application
    {
        #if WINDOWS_PHONE_APP
        #endif
        private TransitionCollection transitions;
        private static ViewModel.MainViewModel
        viewModel = null;

        /// <summary>
        /// Initializes the singleton application
        /// object.  /// This is the first line of authored code
        /// executed, and as such is the logical
        /// equivalent of main() or WinMain().
        /// </summary>
        public App()
        {
            this.InitializeComponent();
            this.Suspending += this.OnSuspending;
        }

        /// <summary>
        /// A static ViewModel used by the views to
        /// bind against.
        /// </summary>
        /// <returns>The MainViewModel object.
        public static ViewModel.MainViewModel
        ViewModel
        {
            get
            {
                // Delay creation of the view model
                until necessary
                if (viewModel == null)
                viewModel = new
                ViewModel.MainViewModel();
                return viewModel;
            }
        }

        /// <summary>
        /// Invoked when the application is launched
        normally by the end user.
```