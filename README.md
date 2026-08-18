The MVVM Pattern
-----------------

Three components
Model - Defines the data
View - Displays data in specific manners
View Model - Abstracts model data and has view-specific business logic.
--
The View data binds to the View Model and uses commands defined in the view model
The View model updates the model as needed

View Model
----------
Implements properties and commands that the view can data bind to.
Notifies the view of state changes through change notification events.
Properties and commands in the view model define the functionality to be offered by the UI.
Supports asynchronous methods for l/0 operations to ensure the UI remains unblocked.

Benefits of MVVM
----------------
The ViewModel allows you to manage code business logic changes without affecting models or views directly.
Better separation of concerns for views and models, where view models and models can be tested independently.
Views can be modified more easily without affecting the ViewModel. 
Teams can work better without interfering with each other.

Implementing MVVM
------------------
Create class for ViewModel
 * Inherit from INotifyPropertyChanged
 * Configure to raise PropertyChanged event each time a bound property's value changes (like in the set method).
Set ViewModel as BindingContext of View (in the constructor)
Bind Ul elements to values and commands
 * Text="{Binding Date Time, StringFormat='{0:T}'}"
 * Command="{Binding RegisterCommand}"
 
MVVM Frameworks
----------------
.NET has several MVVM frameworks.
 * ReactiveUI
 * Prism Library
 * .NET Community MVVM Toolkit
Include commands, navigation helpers, dependency injection/service locator components, and Ul platform integration.

---
o [AlsoNotifyChangeFor] --- > [NotifyPropertyChangedFor]
o [AlsoNotifyCanExecuteFor] --- > [NotifyCanExecuteChangedFor]
o [AlsoValidateProperty] --- > [NotifyDataErrorInfo]
o [AlsoBroadcastChange] --- > [NdtifyPropertyChangeRecipients]
o [ICommand] --- > [RelayCommand]
