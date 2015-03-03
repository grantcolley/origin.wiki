#The Origin Framework

## How To


### Open a new document and pass parameters to it
All document view models inherit the `DocumentViewModel` class. To open a new document call the inherited method `PublishDocument(NavigationSettings navigationSettings)`, passing a `NavigationSettings` object containing information about the target view, document title and parameter.

```C#
            var navigationSettings = new NavigationSettings()
            {
                View = "ExampleDocumentNavigationView",
                Title = "Example Document",
                Data = parameter
            };

            PublishDocument(navigationSettings);
```



### See a documents navigation history
Documents show a breadcrumb style navigation history. Click a link and jump back to the document you came from.

![](https://github.com/grantcolley/origin/raw/master/README-images/navigation-history.png)



### Open a modal window and pass parameters to it
All document and modal view models ultimately inherit the `ViewModelBase` class. To open a modal window call the inherited method `ShowModal(ModalSettings modalSettings)`, passing a `ModalSettings` object containing information about the target view and view model, the window title, height and width, and the parameter.

```C#
            var modalSettings = new ModalSettings()
            {
                Title = "Window Title",
                View = "DevelopmentInProgress.ExampleModule.View.ExampleModalView,DevelopmentInProgress.ExampleModule",
                ViewModel = "DevelopmentInProgress.ExampleModule.ViewModel.ExampleModalViewModel,DevelopmentInProgress.ExampleModule",
                Height = 700,
                Width = 700
            };

            modalSettings.Parameters.Add("parameter", parameter);
            ShowModal(modalSettings);
```



### Process the arguments passed to a view model asynchronously

To process parameters passed to a view model inheriting from `DocumentViewModel`:
```C#
        protected override ProcessAsyncResult OnPublishedAsync(object data)
        {
            // process the data passed into the view model here...

            return new ProcessAsyncResult();
        }
```

To process parameters passed to a view model inheriting from `ModalViewModel`:
```C#
        protected override ProcessAsyncResult OnPublishedAsync(Dictionary<string, object> parameters)
        {
            // process the data passed into the view model here...

            return new ProcessAsyncResult();
        }
```



### Save a document asynchronously
When saving a document by clicking the Save button in the toolbar, Save is called on the view models `DocumentViewModel` base class. You can handle the save asynchronously by overriding the `SaveDocumentAsync()` method in your document view model.

```C#
        protected override ProcessAsyncResult SaveDocumentAsync()
        {
            // do save stuff here...

            return new ProcessAsyncResult();
        }
```


### Indicate when a document has been modified
The `ViewModelBase` class supports property change notification via the method `OnPropertyChanged(string propertyName, bool isDirty = false)`. Passing true to the isDirty parameter will show a “Dirty” indicator as a red asterisk on the document or modal window. Calling inherited method `ResetStatus()` will clear the indicator. 

![](https://github.com/grantcolley/origin/raw/master/README-images/document-dirty.png)



### Show messages in the document pane
To show messages in the document footer call inherited method `ShowMessage(Message message, bool appendMessage = false)` or `ShowMessages(List<Message> messagesToShow, bool appendMessage = false)`.

```C#
            var message = new Message()
            {
                Text = "Message text",
                MessageType = MessageTypeEnum.Error
            };

            ShowMessage(message, true);
```

![](https://github.com/grantcolley/origin/raw/master/README-images/document-messages.png)



### Show a message box
To show a message box call inherited method `ShowMessageBox(MessageBoxSettings messageBoxSettings)`.

```C#
            var message = new Message()
            {
                Title = "Show Info"
                Text = "Example message...",
                MessageType = MessageTypeEnum.Info
            };

            var messageBoxSettings = new MessageBoxSettings() 
            {
                Message = message,
                MessageBoxButtons = MessageBoxButtonsEnum.YesNoCancel
            };

            var result = ShowMessageBox(messageBoxSettings);
```

![](https://github.com/grantcolley/origin/raw/master/README-images/message-box.png)



### Show unhandled exceptions
Unhandled exceptions are ugly. The error message is displayed along with the stack trace and the ability to copy the message and stack trace to the clipboard to be pasted in an email to somebody to look at.

![](https://github.com/grantcolley/origin/raw/master/README-images/unhandled-exceptions.png)



### Obtain a handle on open view models
Probably best explained with an example, the following code illustrates how to populate a list of open document view models. Note the `FindDocumentViewModel` class allows you to specify a _NavigationId_ for returning a specific document view model, or the _ModuleName_ for returning all open document view models for the module. If you do not specify _NavigationId_ or _ModuleName_ then all open document view models will be returned.

```C#
        public ObservableCollection<ViewModelBase> OpenDocuments { get; private set; }

        private void GetDocuments(object param)
        {
            var documentViewModels = new FindDocumentViewModel();
            OnGetViewModels(documentViewModels);

            ViewModelContext.UiDispatcher.Invoke(
                () =>
                {
                    OpenDocuments.Clear();
                    documentViewModels.ViewModels.ForEach(vm =>
                    {
                        if (vm != this)
                        {
                            OpenDocuments.Add(vm);
                        }
                    });
                });
        }
```


### Hide the main application toolbar
The toolbar has a Save, Save All and Refresh buttons. If you don't want to use them but would rather implement your own in your document view model then you can hide the toolbar. Toggle the toolbar on/off by setting the `IsShellToolBarVisible` attribute in the _App.config_ file in the **DevelopmentInProgress.Origin** project.

![](https://github.com/grantcolley/origin/raw/master/README-images/toolbar.png)

