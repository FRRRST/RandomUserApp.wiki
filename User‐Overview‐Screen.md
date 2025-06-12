# 📓 Einleitung
Hier wird erläutert, wie der User-Overview-Screen implementiert wurde.

## 👥 Darstellung der User

Es wurde zunächst ein separates _**Composable UserListItem**_ angelegt, in welchem genaustens definiert ist, wie ein Userelement auszusehen hat.

Dann wird einem _**LazyColumn**_ die Liste der User übergeben, wobei dann jeder User aus der Liste als `**UserListItem**` angelegt wird:

```kotlin
LazyColumn {
    items(sortedUsers) { user ->
        UserListItem(user, onClick = { onUserClick(user)})
        HorizontalDivider()
    }
}
```

Die Verwendung eines LazyColumns ist vor allem aus Performance-Gründen wichtig, da nur Elemente composed werden, die tatsächlich aktuell sichtbar sind.

Somit müssen nicht immer alle User gleichzeitig geladen werden.

## 🗄️ Sortieren & Filtern

Das sortieren ist durch ein Popup möglich.

Nachdem festgelegt wurde, nach welchen Parametern sortiert werden soll, wird ein _**val filteredUsers**_ befüllt:

```kotlin
val filteredUsers = users
    .filter {it.name.contains(searchQuery, ignoreCase = true)}
    .sortedWith(compareBy<User> {
        when(sortBy) {
            "lastname" -> it.name.split(" ").getOrNull(1)?.lowercase() ?: ""
            else -> it.name.split(" ").getOrNull(0)?.lowercase() ?: ""
        }
    }.let {if(ascending) it else it.reversed()})
```

Hierbei ist es wichtig, dass beim Sortieren die Strings immer im _**lowercase**_ verglichen werden, da sich ansonsten auch die Groß- und Kleinschreibung auf die Sortierung auswirken.

Bei dieser Variable wird einmal nach der _**searchQuery**_, also dem Input des Suchfeldes und nach den Filtereinstellungen gefiltert und sortiert.

Der Output ist dann die fertige Liste.

Sofern kein Input in der Suchleiste vorhanden ist, wird sie ignoriert.


