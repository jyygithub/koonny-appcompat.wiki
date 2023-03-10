```kotlin
FlowEventBus.post("action1", "success")
```
```kotlin
FlowEventBus.subscribe<String>("action1") {
    Log.d("event", it)
}
```