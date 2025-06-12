# 📓 Einleitung

Diese Flag wird global genutzt, um zu überprüfen, ob sich der User im Admin Modus befindet.

## 👨🏻‍💻 Implementierung

Diese Flag wurde als _**singleton**_ implementiert und definiert den Boolean _**isAdmin**_:

```kotlin
object AdminState {
    var isAdmin by mutableStateOf(false)
}
```