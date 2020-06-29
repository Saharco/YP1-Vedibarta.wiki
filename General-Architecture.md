# MVVM
In general, the application is implemented using the MVVM design-pattern. MVVM suggests that a GUI-heavy app shall be composed of these 3 main components:
* ### Model 
    This component is responsible to the "business logic". It manages communication with the back-end (remote-database, users authentication, etc) and the local-database for caching reasons.
* ### View 
    This component decides how to display the necessary information to the user (but not what information to display). It also listens to user-interactions and notify the View-Model about them. Like other design-patterns, in MVVM the View does not contain any logic whatsoever.
* ### View-Model 
    This component serves as a coordinator between the Model and the View. Essentially, it contains all logic that's relevant to the Views, but not to the entire system.  
In comparison to MVP's Presenter, it exposes observable data to the Views, instead of notifying the the necessary Views itself when the presented data is changed.

## MVVM in the Android Ecosystem
This app implements the MVVM design-pattern using multiple external libraries, all under [Android Jetpack](https://developer.android.com/jetpack).  
The View component is composed mainly of android's Activities and Fragments. As to pure MVVM, any of our implementation of these abstract classes do not contain any logic. They only define their respective screen's graphic interfaces and enact on events which their View-Models dictate (such as displaying error messages and navigating to another Activity/Fragment).  
The View-Model is implemented using Jetpack's [ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel) and [LiveData](https://developer.android.com/topic/libraries/architecture/livedata) libraries.