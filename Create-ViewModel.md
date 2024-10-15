ViewModel classes will be responsible to manage our business logic. 

```kotlin
class AuthenticationViewModel
@Inject constructor(private val dataManager: DataManager) : BaseViewModel() {
    //your business logic here
}
```

Inject into dependency injection modules in `ViewModelModule.kt` file

```kotlin
@Module
abstract class ViewModelModule{

    @Binds
    @IntoMap
    @ViewModelKey(AuthenticationViewModel::class)
    abstract fun bindAuthenticationViewModel(authViewModel: AuthenticationViewModel): ViewModel

}
```