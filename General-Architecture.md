# MVVM
In general, the application is implemented using the MVVM design-pattern. MVVM suggests that a GUI-heavy app shall be composed of these 3 main components:
* ### Model 
    This component is responsible to the "business logic". It manages communication with the back-end (remote-database, users authentication, etc) and the local-database for caching reasons.
* ### View 
    This component decides how to display the necessary information to the user (but not what information to display). It also listens to user-interactions and notify the View-Model about them. Like other design-patterns, in MVVM the View does not contain any logic whatsoever.
* ### View-Model 
    This component serves as a coordinator between the Model and the View. Essentially, it contains all logic that's relevant to the Views, but not to the entire system. In comparison to MVP's Presenter, it exposes observable data to the Views, instead of notifying the necessary Views itself when the presented data is changed.

## MVVM in the Android Ecosystem
This app implements the MVVM design-pattern using multiple external libraries, all under [Android Jetpack](https://developer.android.com/jetpack)'s suite of libraraies.  
The View component is composed mainly of android's Activities and Fragments. As to pure MVVM, any of our implementation of these abstract classes do not contain any logic. They only define their respective screen's graphic interfaces and enact on events which their View-Models dictate (such as displaying error messages and navigating to another Activity/Fragment).  
The View-Model is implemented using Jetpack's [ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel) and [LiveData](https://developer.android.com/topic/libraries/architecture/livedata) libraries. The ViewModel library is very helpful for that task since it allows us to save the view's state even through configuration changes, and without reading the state from disk, which boosts performances. The LiveData is our observable implementation of choice since it is lifecycle-aware. Meaning, it helps reduces boiler-plate while guaranteeing we will not accidentally have some fragment or activities leaked beyond their death.

### Data-Binding
In addition to the previously mentioned libraries, we also utilize the [DataBinding](https://developer.android.com/topic/libraries/data-binding) library with some of our Views.  
This library (like [ViewBinding](https://developer.android.com/topic/libraries/view-binding)) uses code-generation in order to provide type-safe interactions with the View's layout through code. The additional benefit of DataBinding compared to ViewBinding and kotlin's synthetic-extensions is the ability to bind data to the View's layout right from its XML files, using its expression-language. This features proves to be very helpful in reducing boiler-plate code inside of the Fragment/Activity classes which both improves readability and minimize chances for bugs.  

### Event Handling
Often, we need the View-Model to notify the View of events which need to be handled only once. Some examples for that include: displaying a Toast message, navigating to a different screen or displaying a pop-up dialog. Doing so with our observable implementation of choice (LiveData) isn't as obvious as it may seem. The main problem being that on every recreation of the Activity/Fragment the LiveData's listener is called. That means that when the user rotates his phone, the event that already been handled will be handled once again. Another thing worth discussion is the way we represents different events. We decided to take advantage of Kotlin's *sealed classes* like so:
```kotlin
// In the View-Model class:
class MyViewModel : ViewModel() {
    private val _event = MutableLiveData<Event>()
    val event: LiveData<Event> = _event
    ...
    sealed class Event {
        var handled = false
        data class DisplayMessage(val message: String) : Event()
        object NavigateBack : Event()
        ...
    }
}
```

Using *sealed classes* in such a way lets us write concise and simple code in our View as follow:
```kotlin
// in the View
class MyFragment : Fragment() {
    val viewModel: MyViewModel by viewModels()
    ...
    override fun onCreateView(...) {
        event.observe(viewLiveCycle) {
            when (it) {
                is DisplayMessage -> this.displayMessage(event.message)
                is NavigateBack -> ...
                ...
            }
        }
    }
}
```

### Regarding Adapters
In many screens in the app we need to display the same view multiple time with slight data differences. An example to this can be found in the student's profile creation screen when a students creates his profile and has to select his characteristics and hobbies. Every single *bubble* in that screen is a View that interacts with the user and has to have some logic attached to it. Hence, every *bubble* has its own View-Model to properly handle its logic.
Since all of these *bubbles* resides in the same screen and logically share the same goal (characteristics/hobbies selection), they are created by the View's (Fragment) View-Model and are then sent by the View to its contained adapter that populate these *bubbles*. The adapter inflates the *bubble*'s layout when necessary and supply to it the appropriate View-Model from the View-Models list. Those sub-View-Models are usually implemented as *inner classes* to the main View-Model so that they could update the state of the main View in response to user interactions with the sub-Views.  
This pattern can be found all throughout the app when complex views need to be populated in a recycler-view or similar, adapter-based, Views.

### Single Activity Architecture
Transitionally, android apps were used to be implemented so that every screen is its own Activity. This design philosophy is very problematic since at any time only one Activity can be displayed on screen (kinda). In addition, transitions between Activities are very limited and cannot involve complicated animations.  
In order to avoid these problems the app is implemented to closely resemble a newer pattern, which is now considered best-practice by google, called Single Activity Architecture. The app is (almost) implemented using only a single Activity, with all of the different *screens* in the app being their own Fragments instead of Activities. Working in such a way eliminates the problems mentioned above.  
One additional benefit of using a single Activity is better separation of concerns. When using multiple Activities, data that needs to be shared all across the *visual component of the application* must be declared as a top level variable which means it's also accessible to the other components of the app. Alternatively, in Single Activity Architecture, it can simply reside in the single Activity since it is accessible to all visual elements.  
For a finer-grain access control we simply bind our View-Model to a specific level in our Fragment hierarchy. For example, the teacher searching mechanism is structured in the following way: we have one *parent* Fragment containing multiple *child* Fragments using a ViewPager. The *parent* Fragment is bounded to a View-Model containing all the logic (input validity-checking and calling our teacher searching implementation). The *child* Fragments interact with the *parent's* View-Model to notify it of user's actions and retrieve the data from it that is relevant to them. That way, when the user clicks a button in one of the fragments, the other Fragments can be updated accordingly.  