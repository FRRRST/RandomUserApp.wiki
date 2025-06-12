# 📓 Einleitung

Hier werden QR-Codes erfasst und überprüft, ob sie mit einem User übereinstimmen.

Dieser Prozess wird jeden Kamera Frame ausgeführt.

## 🎨 Bild Konversion

Zunächst holt sich die Funktion die rohe Bilddatei der Kamera:

```kotlin
val mediaImage = imageProxy.image
```

Danach wird es in ein _**InputImage**_ konvertiert, was notwendig ist, da _**ML Kit**_ damit umgehen kann:

```kotlin
val image = InputImage.fromMediaImage(mediaImage, imageProxy.imageInfo.rotationDegrees)
```

## ✔️ Scan-Prozess

Mit der Hilfe von _**ML Kit's Barcode Scanner**_ wird jetzt nach allen QR-Codes gescannt:

```kotlin
scanner.process(image)
```

Wird ein QR-Code gefunden, werden die _**rawValues**_ gelesen und es wird versucht diese in einen Integer umzuwandeln:

```kotlin
.addOnSuccessListener {barcodes ->
    for(barcode in barcodes) {
        val userId = barcode.rawValue?.toIntOrNull()
    }
}
```

Gelingt dies, wird nun in der Datenbank geprüft, ob ein User mit dieser ID existiert:

```kotlin
CoroutineScope(Dispatchers.IO).launch {
    val user = AppDatabase.getInstance(context).userDao().getUserById(userId)
}
```

## 🧭 Berechnung der Position

Um die korrekte Position des QR-Codes zurückzugeben, wird zunächst einmal die _**Bounding Box**_ des QR-Codes geholt und in ein _**Rect**_ umgewandelt, damit es in einem _**Composable**_ genutzt werden kann:

```kotlin
val box = barcode.boundingBox
if(box != null) {
    val composeRect = Rect(
        left = box.left.toFloat(),
        top = box.top.toFloat(),
        right = box.right.toFloat(),
        bottom = box.bottom.toFloat()
    )
}
```

Zum Schluss wird dieses _**Rect**_ an die UI zurückgegeben:

```kotlin
withContext(Dispatchers.Main) {
        onUserFound(user, composeRect)
}
```