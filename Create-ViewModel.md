ViewModel classes will be responsible to manage our business logic. 

```kotlin
class AuthenticationViewModel
@Inject constructor(private val dataManager: DataManager) : BaseViewModel() {
    //your business logic here
}
```