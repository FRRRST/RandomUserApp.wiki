# 📓 Einleitung

Bei UserDao handelt es sich um ein Interface, welches als Data Access Object markiert ist.

Hier wird definiert, wie man mit der Tabelle der Datenbank interagiert.

## 👨🏻‍💻 Implementierung

Es wurden fünf Funktionen definiert:

* insertAll(): Fügt eine Liste von Usern in die Tabelle ein
* getAll(): Gibt alle User aus der Tabelle zurück
* clearAll(): Löscht alle User aus der Tabelle
* getUserById(): Gibt einen spezifischen User, der anhand seiner ID ermittelt wird, zurück
* update(): Aktualisiert einen bestimmten User

So wurden diese Funktionen implementiert:

```kotlin
@Dao
interface UserDao {
    @Insert
    suspend fun insertAll(users: List<User>)

    @androidx.room.Query("SELECT * FROM users")
    suspend fun getAll(): List<User>

    @androidx.room.Query("DELETE FROM users")
    suspend fun clearAll()

    @androidx.room.Query("SELECT * FROM users WHERE id = :id")
    suspend fun getUserById(id: Int): User?

    @Update
    suspend fun update(user: User)
}
```