# 📓 Einleitung

Um die API nutzen zu können, wird Retrofit HTTP genutzt.

## 🖥️ Inteface

Es wird ein _**Retrofit HTTP client Interface**_ erstellt, welches GET-Anfragen an die API stellt:

```kotlin
interface RandomUserApi {
    @GET("api")
    suspend fun getUsers(@Query("results") count: Int): RandomUserResponse
}
```

Außerdem wird an die Anfrage noch die Anzahl der angefragten User angehängt.

## 🗺️ Mapping

Zunächst gibt es die _**Data Class ApiUser()**_, welches die Struktur der JSON Antwort darstellt:

```kotlin
fun ApiUser.toUser(): User {
    val salt = generateSalt()
    return User(
        name = "${name.first} ${name.last}",
        email = email,
        password = hashPassword(login.password, salt),
        salt = salt,
        phoneNumber = phone,
        address = location.street.name,
        birthday = formatDate(dob.date),
        profilePicture = picture.large,
        qrCode = null
    )
}
```

Danach wird dieser _**ApiUser**_ in den von der App genutzten **_[User](https://github.com/FRRRST/RandomUserApp/wiki/%F0%9F%91%A4-User)_** konvertiert:

```kotlin
fun ApiUser.toUser(): User {
    val salt = generateSalt()
    return User(
        name = "${name.first} ${name.last}",
        email = email,
        password = hashPassword(login.password, salt),
        salt = salt,
        phoneNumber = phone,
        address = location.street.name,
        birthday = formatDate(dob.date),
        profilePicture = picture.large,
        qrCode = null
    )
}
```

Bei der Konversion wird das Passwort mit einem zuvor generierten Salt gehasht.

Dieser Prozess wird von dem Util _**[SecurityUtils](https://github.com/FRRRST/RandomUserApp/wiki/%F0%9F%94%91-Security-Utils)**_ gehandhabt.

## 👾 Retrofit Client

Hierbei wurde eine singleton Instanz eines _**Retrofit Clients**_ implementiert.

Dieser Client ist mit einer _**Base URL**_ und eine _**Gson Converter**_ konfiguriert:

```kotlin
object RetrofitClient {
    val api: RandomUserApi by lazy {
        retrofit2.Retrofit.Builder()
            .baseUrl("https://randomuser.me")
            .addConverterFactory(retrofit2.converter.gson.GsonConverterFactory.create())
            .build()
            .create(RandomUserApi::class.java)
    }
}
```

Der _**Gson Converter**_ ist hierbei für die Deserialisierung der JSON Antwort zuständig.

## 👨🏻‍💻 Weitere Implementierungen

Die Funktion _**fillDatabase() {}**_ befüllt die Datenbank mit der angegebenen Anzahl an zufällig generierten Usern:

```kotlin
suspend fun fillDatabase(count: Int, dao: UserDao) {
    try {
        val response = RetrofitClient.api.getUsers(count)
        val users = response.results.map {it.toUser()}
        dao.insertAll(users)
    } catch (e: Exception) {
        e.printStackTrace()
    }
}
```

Mit _**val response**_ wird mit der_** Base URL**_ und der _**getUsers() **_Funktion zum Beispiel so eine API Anfrage gebaut:

> https://randomuser.me/api?results=10

Eine weitere wichtige Funktion hier ist _**clearDatabase()**_, welche die Funktion _**clearAll()**_ von _**[UserDao](https://github.com/FRRRST/RandomUserApp/wiki/%F0%9F%93%A6-UserDao)**_ aufruft:

```kotlin
suspend fun clearDatabase(dao: UserDao) {
    try {
        dao.clearAll()
    } catch (e: Exception) {
        e.printStackTrace()
    }
}
```