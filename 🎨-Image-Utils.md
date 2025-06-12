# 📓 Einleitung

Hier geht es um Utilities, die bei dem Umgang mit Bildern genutzt werden.

## 👨🏻‍💻 Implementierung

Bei einem Import von Bildern (z.B. bei der [Anlage](https://github.com/FRRRST/RandomUserApp/wiki/%F0%9F%92%BB-Create%E2%80%90User%E2%80%90Screen) oder [Bearbeitung](https://github.com/FRRRST/RandomUserApp/wiki/%F0%9F%94%8D-User%E2%80%90Detail%E2%80%90Screen) eines Users) wird der Pfad zum Bild nur temporär gespeichert.

Damit das Profilbild aber auch nach einem Neustart der Applikation erhalten bleibt, wurde hier eine Funktion definiert, mit der eine Kopie des Bildes angefertigt und im internen App-Speicher abgespeichert wird:

```kotlin
fun saveImageToInternalStorage(context: Context, uri: Uri): String? {
    return try {
        val inputStream = context.contentResolver.openInputStream(uri) ?: return null
        val fileName = "profile_${System.currentTimeMillis()}.jpg"
        val file = File(context.filesDir, fileName)
        val outputStream = FileOutputStream(file)

        inputStream.copyTo(outputStream)

        inputStream.close()
        outputStream.close()

        file.absolutePath
    } catch (e: Exception) {
        e.printStackTrace()
        null
    }
}
```