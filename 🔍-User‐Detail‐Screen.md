# 📓 Einleitung
Hier wird Erläutert, wie die Kernfeatures des User-Detail-Screens implementiert wurden.

## 📘 Allgemeines

Damit die Detailseite sich an den jeweiligen User anpasst, wird sich direkt am Anfang über einen _**LaunchedEffect(userId) {}**_ der User geholt, um dann die Daten des Users nutzen zu können:

```kotlin
LaunchedEffect(userId) {
    user = AppDatabase.getInstance(context).userDao().getUserById(userId)
}
```

Die User ID erhält dieser Screen durch _**[Main Activity](https://github.com/FRRRST/RandomUserApp/wiki/%F0%9F%8E%AF-Main-Activity)**_.

## 📷 QR-Code Generierung

Um einen QR-Code zu generieren, wird eine Bitmap aus dem Util _**[QRGenerator](https://github.com/FRRRST/RandomUserApp/wiki/%F0%9F%8F%AD-QR%E2%80%90Generator)**_ geholt:

```kotlin
val qrBitmap = QRGenerator.generateQRCode(user?.id.toString())
```

Diese Bitmaps wird dann als Bild dargestellt:

```kotlin
qrBitmap?.let {
    Image(
        bitmap = it.asImageBitmap(),
        contentDescription = "QR-Code-Image",
        modifier = Modifier
            .size(sizeBigUI.dp)
            .padding(top = paddingSmallUI.dp)
    )
}
```

## ✏️ Bearbeitung der Userdaten

Die abgebildeten Userdaten befinden sich eigentlich in einer Box.

Wenn man sich im [Admin Modus](https://github.com/FRRRST/RandomUserApp/wiki/%F0%9F%8E%8F-Admin-State) befindet und diese Box anklickt, wird das Popup zum editieren der Userdaten angezeigt.

Dieses Popup ist eigentlich fast genauso aufgebaut, wie der _**[Create-User-Screen](https://github.com/FRRRST/RandomUserApp/wiki/%F0%9F%92%BB-Create%E2%80%90User%E2%80%90Screen)**_.

Diesmal wird der User aber nicht neu in die Datenbank eingefügt, sondern sein bestehender User wird mit dem Util _**[UserDao](https://github.com/FRRRST/RandomUserApp/wiki/%F0%9F%93%A6-UserDao)**_ aktualisiert:

```kotlin
CoroutineScope(Dispatchers.IO).launch {
    AppDatabase.getInstance(context).userDao().update(updatedUser)
    val refreshedUser = AppDatabase.getInstance(context).userDao().getUserById(userId)
    withContext(Dispatchers.Main) {
        showEditDialog = false
        user = refreshedUser
        snackbarHostState.showSnackbar("Der User wurde erfolgreich aktualisiert.")
    }
}
```