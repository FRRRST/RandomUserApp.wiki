# 📓 Einleitung
Hier geht es um die implementierte _**Data Class User**_.

## 👥 Tabelle "Users"

Die Tabelle Users hat folgende Spalten:

* Name
* E-Mail
* Passwort
* Salt
* Geburtstag
* Telefonnummer (optional)
* Adresse (optional)
* Profilbild (optional)

Die optionalen Felder müssen hierbei nicht zwingend ausgefüllt werden.

## 👨🏻‍💻 Implementierung

So sieht die Implementierung aus:

```kotlin
@Entity(tableName = "users")
data class User(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val name: String,
    val email: String,
    val password: String,
    val salt: String,
    val phoneNumber: String?,
    val address: String?,
    val birthday: String,
    val profilePicture: String?
)
```
