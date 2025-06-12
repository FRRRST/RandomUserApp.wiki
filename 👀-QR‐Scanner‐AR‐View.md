# 📓 Einleitung

Diese Utility zeig eine live Ansicht der Kamera.

Diese Ansicht wird hier stetig mit dem _**[Barcode Analyzer](https://github.com/FRRRST/RandomUserApp/wiki/%F0%9F%93%8A-Barcode-Analyzer)**_ nach QR-Codes gescannt.

## 🤖 Android View

Mit der Einbindung eines _**Android Views**_, wird der Kamera Feed auf dem Bildschirm abgebildet:

```kotlin
AndroidView(
    factory = {ctx ->
        val previewView = PreviewView(ctx)
        ..
        previewView
    }
)
```

## 🎥 Kamera

Als nächstes wird der _**Camera Provider**_ von _**CameraX**_ benötigt:

```kotlin
val cameraProviderFuture = ProcessCameraProvider.getInstance(ctx)

cameraProviderFuture.addListener({
    val cameraProvider = cameraProviderFuture.get()

    ..

}, ContextCompat.getMainExecutor(ctx))
```

Und danach wird die _**Camera Preview**_ gebaut, wodurch der Feed sichtbar wird:

```kotlin
val preview = Preview.Builder().build().also {
    it.surfaceProvider = previewView.surfaceProvider
}
```

## 📊 Analyzer

Für die Bildanalyse wird dieser _**Analyzer**_ gebaut:

```kotlin
val analyzer = ImageAnalysis.Builder()
    .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)
    .build()
```

Mit _**STRATEGY_KEEP_ONLY_LATEST**_ werden Lags vermieden.

Danach muss dem Analyzer der _**[Barcode Analyzer](https://github.com/FRRRST/RandomUserApp/wiki/%F0%9F%93%8A-Barcode-Analyzer)**_ zugewiesen werden, um QR-Codes zu erfassen:

```kotlin
analyzer.setAnalyzer(
    Executors.newSingleThreadExecutor(),
    BarcodeAnalyzer(context, onUserFound)
)
```

## ♻️ Lifecycle

Zum Schluss muss der _**Camera Provider**_ noch an den _**Lifecycle**_ gebunden werden, damit dieser Prozess automatisch beendet wird, sobald wir diese Ansicht verlassen:

```kotlin
cameraProvider.unbindAll()
cameraProvider.bindToLifecycle(
    lifecycleOwner,
    cameraSelector,
    preview,
    analyzer
)
```