# 📓 Einleitung
Im Folgenden wird beschrieben, wie die wichtigsten Funktionen und Elemente des Create-User-Screens implementiert wurden

## 📘 Allgemeines

Im Allgemeinen wurden alle Felder gleich implementiert.

Es handelt sich dabei um _**OutlinedTextFields**_, deren Parameter sich teilweise unterscheiden.

Beispielsweise wurde dem Passwort- oder E-Mail-Feld der richtige _**KeyboardType**_ zugewiesen und es wurden die _**Labels**_ abgeändert.

```kotlin
OutlinedTextField(
    value = phone,
    onValueChange = {phone = it},
    label = { Text("Telefon") },
    modifier = Modifier
        .focusRequester(focusPhone),
    keyboardOptions = KeyboardOptions.Default.copy(keyboardType = KeyboardType.Phone, imeAction = ImeAction.Next),
    keyboardActions = KeyboardActions(onNext = {focusAddress.requestFocus()}),
    colors = TextFieldDefaults.colors(
        focusedIndicatorColor = SRHOrange,
        unfocusedIndicatorColor = Color.Gray,
        cursorColor = SRHOrange,
        focusedLabelColor = SRHOrange,
        focusedContainerColor = Color.Transparent,
    )
)
```
> Beispiel Textfeld

## 🔍 Focus

Damit die Tastatur beim Ausfüllen des Formulars die einzelnen Textfelder nicht überdeckt, wurde ein _**FocusRequester**_ implementiert, um das aktuelle Textfeld immer zu fokussieren.

```kotlin
val (focusLastName, focusEmail, focusPassword, focusPhone, focusAddress, focusBirthday) = remember { FocusRequester.createRefs()}
```
> Definition der _**FocusRequester**_ Referenzen

```kotlin
modifier = Modifier
    .focusRequester(focusLastName)
```
> Focus Zuweisung

```kotlin
keyboardActions = KeyboardActions(onNext = {focusEmail.requestFocus()})
``` Focus Request
> 
## 📅 Birthday Picker

Damit sich beim anklicken des Geburtstags Textfeldes ein Kalender öffnet, wurde ein separates _**DatePicker Composable**_ erstellt.

Dieses _**Composable**_ kann durch zwei Aktionen sichtbar werden:

**1. Manuelles anklicken des Textfeldes**
Damit sich beim manuellen anklicken auch tatsächlich das richtige Popup öffnet, wurde eine interactionSource definiert:

```kotlin
val birthdayInteraction = remember { MutableInteractionSource()}

OutlinedTextField(
    ..
    interactionSource = birthdayInteraction,
    ..
)
```

Danach wird ein _**LaunchedEffect(birthdayInteraction) {}**_ ausgelöst:

```kotlin
LaunchedEffect(birthdayInteraction) {
    birthdayInteraction.interactions.collect { interaction ->
        if (interaction is androidx.compose.foundation.interaction.PressInteraction.Release) {
            showBirthdayPicker = true
        }
    }
}
```


**2. Wechsel zum Textfeld durch einen Focus Request**
Hierfür wurde im vorherigen Textfeld eine _**keyboardAction onNext**_ definiert, bei der sich der Focus zwar auf das Textfeld verlegt, aber der Kalenderdialog direkt sichtbar wird:

```kotlin
OutlinedTextField(
    ..
    keyboardActions = KeyboardActions(onNext = {
        focusBirthday.requestFocus()
        showBirthdayPicker = true
    }),
    ..
)
```

## ⚠️ Input Check

Bevor der User angelegt wird, muss zunächst noch überprüft werden, ob alle Pflichtfelder ausgefüllt wurden:

```kotlin
if(firstName.isBlank() || lastName.isBlank() || email.isBlank() || password.isBlank() || birthday.isBlank()) {
    CoroutineScope(Dispatchers.Main).launch {
        snackbarHostState.showSnackbar("Bitte fülle alle Pflichtfelder aus.")
    }
}
```

Sind aber alle Pflichtfelder befüllt, wird noch überprüft, ob die angegebene E-Mail-Adresse dem folgenden Pattern gerecht wird:

```kotlin
val emailPattern = Regex("^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}$")

else if (!email.matches(emailPattern)){
    CoroutineScope(Dispatchers.Main).launch {
        snackbarHostState.showSnackbar("Bitte gib eine gültige E-Mail-Adresse ein.")
    }
}
```

Laut diesem Pattern muss die E-Mail-Adresse eine Zeichenfolge, dann ein _**@**_, dann einen _**.**_ und zum Schluss noch mindestens zwei Buchstaben besitzen.

_Zum Beispiel: m4X.Mustermann@mustermail.de_

## 📑 Anlage in der Datenbank

Zum Schluss muss der User noch in der Datenbank angelegt werden.

Hierfür werden erstmal alle Parameter des _**[Users](https://github.com/FRRRST/RandomUserApp/wiki/%F0%9F%91%A4-User)**_ befüllt und zum Schluss wird dieser User mit der Funktion _**[insertAll()](https://github.com/FRRRST/RandomUserApp/wiki/%F0%9F%93%A6-UserDao)**_ in die Datenbank eingefügt.