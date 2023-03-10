```kotlin
class MainActivity : BaseActivity<ActivityMainBinding>(ActivityMainBinding::inflate), StatusModule {

    override fun onPrepareValue() {
        super.onPrepareValue()
    }

    override fun onPrepareWidget() {
        super.onPrepareWidget()
    }

    override fun onPrepareData() {
        super.onPrepareData()
    }

    override fun onStatusRetry() {
        lifecycleScope.launch {
            delay(2000L)
            finishLoading()
        }
    }

    override fun viewBindStatus(): View {
        return binding.button
    }

}
```