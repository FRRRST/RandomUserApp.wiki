# 📓 Einleitung
Im Folgenden wird erläutert, wie die Kernelemente des QR-Scanner-Screens implementiert wurden.

## 🛑 Permission

Damit dieser Screen richtig funktionieren kann, muss die Applikation die Berechtigung haben, um die Kamera verwenden zu dürfen.

Um die Berechtigung einzuholen, wird ein _**LaunchedEffect(Unit) {}**_ ausgeführt, welcher den User auffordert die Applikation zu berechtigen:

```kotlin
val permissionLauncher = rememberLauncherForActivityResult(
    ActivityResultContracts.RequestPermission()
) {granted ->
    hasPermission = granted
}

LaunchedEffect(Unit) {
    if(ContextCompat.checkSelfPermission(
            context,
            android.Manifest.permission.CAMERA
        ) == PackageManager.PERMISSION_GRANTED
    ) {
        hasPermission = true
    } else {
        permissionLauncher.launch(android.Manifest.permission.CAMERA)
    }
}
```

## 📱 QRScannerARView

Wenn ein User gefunden wurde, wird mit dem val _**onUserFound**_ ein neues Overlay der _**overlays**_ Map hinzugefügt:

```kotlin
val overlays = remember {mutableStateMapOf<Int, UserOverlay>()}

val onUserFound: (User, Rect) -> Unit = { user, rect ->
    overlays[user.id] = UserOverlay(
        user = user,
        rect = rect,
        lastSeenTime = System.currentTimeMillis()
    )
}
```

## 👤 User Overlay Panel

Das User Overlay Panel ist ein separates _**Composable**_.

Es wird für jedes Element in der _**overlays**_ Map ein neues Panel erstellt:

```kotlin
overlays.values.forEach {overlay ->
    UserOverlayPanel(user = overlay.user, rect = overlay.rect, onClick = {navController.navigate("user_detail/${overlay.user.id}")})
}
```

## 💧 Clean-Up

Damit die User Overlay Panel nicht für immer auf dem Bildschirm bleiben, wird ein _**LaunchedEffect(Unit) {}**_ ausgelöst, um veraltete Panels zu löschen.

Das Löschintervall wird durch die Variable _**cleanupInterval**_ definiert.

```kotlin
LaunchedEffect(Unit) {
    while(true) {
        delay(cleanupInterval)
        val now = System.currentTimeMillis()
        overlays.entries.removeIf {now - it.value.lastSeenTime > overlayTimeout}
    }
}
```