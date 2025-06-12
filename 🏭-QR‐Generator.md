# 📓 Einleitung

Mit dieser singleton Utility werden die QR-Codes generiert.

## 👨🏻‍💻 Implementierung

Zuerst wird sichergestellt, dass der QR-Code _**UTF-8**_ unterstützt, damit der String richtig enkodiert werden kann:

```kotlin
val hints = mapOf(
    EncodeHintType.CHARACTER_SET to StandardCharsets.UTF_8.name()
)
```

Danach wird _**ZXing's QRCodeWriter**_ genutzt, um eine _**2D Bit Matrix**_ zu generieren:

```kotlin
val bitMatrix = QRCodeWriter().encode(content, BarcodeFormat.QR_CODE, size, size, hints)
```

Als Nächstes wird eine _**Bitmap**_ erstellt, welche dann mit den QR-Code Daten gefüllt wird:

```kotlin
val bitmap = createBitmap(size, size, Bitmap.Config.RGB_565)

for(x in 0 until size) {
    for(y in 0 until size) {
        bitmap[x, y] =
            if (bitMatrix[x, y]) android.graphics.Color.BLACK else android.graphics.Color.WHITE
    }
}
bitmap
```

Diese _**Bitmap**_ wird dann zurückgegeben.
