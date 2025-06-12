# 📓 Einleitung

Hier geht es um Utilities, die für die Passwortsicherheit genutzt werden.

## 🧂 Salt Generierung

Um einen Salt zu generieren, wird ein 16-Byte Array erstellt, welches mit zufälligen Werten gefüllt wird.

Am Ende wird dieses Byte Array als ein _**Base64 String**_ enkodiert:

```kotlin
fun generateSalt(): String {
    val salt = ByteArray(16)
    SecureRandom().nextBytes(salt)
    return Base64.encodeToString(salt, Base64.NO_WRAP)
}
```

## 🔏 Hashing

Damit das Password nicht als Klartext abgespeichert wird, wurde ein Hashing-Verfahren implementiert.

Zunächst wird das Password mit einem Salt kombiniert.

Danach wird dieser String mit einem _**SHA-256 Algorithmus**_ gehasht.

Zum Schluss wird das gehashte _**Byte Array**_ in einen hexadezimal String konvertiert:

```kotlin
fun hashPassword(password: String, salt: String) :String {
    val combined = password + salt
    val digest = MessageDigest.getInstance("SHA-256").digest(combined.toByteArray())
    return digest.joinToString("") {"%02x".format(it)}
}
```
