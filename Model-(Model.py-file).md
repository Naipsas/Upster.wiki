Model (MVC)
--

The model represents the data of the program. It uses observables, essentially when important data is changed, any interested listener gets notified through a callback mechanism.

### Classes

1. **Application**: represents an app that's available on the store.
2. **Library**: represents a collection of apps available on your computer (installed).
3. **Store**: represents the collection of available apps in Upster.
4. **Model**: represents the complete data model. It's exposed for the main script.
5. **Observable**: auxiliar class to implement MVC.
