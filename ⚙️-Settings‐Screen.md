# 📓 Einleitung

Im Folgenden werden die wichtigsten Funktionen des Settings-Screens erläutert.

## 📄 Popups

Um die Datenbank zu befüllen oder zu leeren, werden Popups genutzt, um die eigentliche UI des Screens so leer und simpel wie möglich zu halten.

Popups werden als separate _**Composables**_ definiert, in denen ein _**AlertDialog**_ befüllt wird:

```kotlin
AlertDialog(
onDismissRequest = onDismiss,
confirmButton = {
    TextButton(
        colors = ButtonDefaults.textButtonColors(
            contentColor = SRHOrange
        ),
        onClick = {
            onConfirm()
        }) {
        Text("Fortfahren")
    }
},
dismissButton = {
    TextButton(
        onClick = onDismiss,
        colors = ButtonDefaults.textButtonColors(
            contentColor = SRHOrange
        )
    ) {
        Text("Abbrechen")
    }
},
title = { Text("Möchtest du wirklich die Datenbank leeren?") },
)
```
> Beispiel: Datenbank leeren Popup

Das Popup wird dann angezeigt, sobald der zugehörige Knopf gedrückt wurde.

Der einzige Unterschied zwischen den Popups ist der _**onConfirm{}**_ Parameter.

## 📂 Datenbank befüllen

Wenn das onConfirm{} Event des Popups ausgelöst wurde, startet eine Coroutine, in der die [_**fillDatabase(count: Int, dao: UserDao) {}**_](https://github.com/FRRRST/RandomUserApp/wiki/%F0%9F%8C%90-Random-User-API) Funktion der _**RandomUserApi**_ aufgerufen wird:

```kotlin
CoroutineScope(Dispatchers.IO).launch {
    try {
        val db = AppDatabase.getInstance(context)
        val dao = db.userDao()

        fillDatabase(count, dao)
        withContext(Dispatchers.Main) {
            snackbarHostState.showSnackbar("Datenbank wurde erfolgreich mit $count Usern befüllt.")
        }
    } catch (e: Exception) {
        withContext(Dispatchers.Main) {
            snackbarHostState.showSnackbar("Fehler beim Befüllen der Datenbank: ${e.message}")
        }
    }
}
```

## 📁 Datenbank leeren

Wenn das onConfirm{} Event des Popups ausgelöst wurde, startet eine Coroutine, in der die [_**clearDatabase(dao: UserDao**_](https://github.com/FRRRST/RandomUserApp/wiki/%F0%9F%8C%90-Random-User-API) Funktion der _**RandomUserApi**_ aufgerufen wird:

```kotlin
CoroutineScope(Dispatchers.IO).launch {
    try {
        val db = AppDatabase.getInstance(context)
        val dao = db.userDao()

        clearDatabase(dao)
        withContext(Dispatchers.Main) {
            snackbarHostState.showSnackbar("Datenbank wurde erfolgreich geleert.")
        }
    } catch (e: Exception) {
        withContext(Dispatchers.Main) {
            snackbarHostState.showSnackbar("Fehler beim Leeren der Datenbank.")
        }
    }
}
```

## 💼 Admin Modus

Sobald man den zugehörigen Knopf betätigt, wird die _**isAdmin**_ Flag des _**[AdminState](https://github.com/FRRRST/RandomUserApp/wiki/%F0%9F%8E%8F-Admin-State)**_ Utils geändert:

```kotlin
onClick = {
    isAdmin = !isAdmin
    CoroutineScope(Dispatchers.Main).launch {
        snackbarHostState.showSnackbar(if (isAdmin) "Du bist jetzt im Admin Modus" else "Du bist jetzt im User Modus")
    }
}
```