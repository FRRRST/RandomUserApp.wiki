# 📓 Einleitung

Hier wird die Datenbank erstellt.

Dafür wird die Klasse RoomDatabase() genutzt.

## 👨🏻‍💻 Implementierung

Damit _**Room**_ weiß welche Tabelle zur Datenbank gehört, wird dies hier definiert:

```kotlin
@Database(entities = [User::class], version = 2)
```

Die Klasse _**AppDatabase**_ erbt von _**RoomDatabase**_ und diese Klasse erhält auch Zugriff auf _**[UserDao](https://github.com/FRRRST/RandomUserApp/wiki/%F0%9F%93%A6-UserDao)**_:

```kotlin
abstract class AppDatabase: RoomDatabase() {abstract fun userDao(): UserDao}
```

Es ist wichtig, dass es sich hierbei um ein _**companion object**_ handelt, um sicherzustellen, dass es nur eine Instanz der Datenbank in der gesamten Applikation gibt:

```kotlin
companion object {..}
```

Mit _**getInstance()**_ wird eine Instanz erstellt, sofern es noch keine gibt:

```kotlin
@Database(entities = [User::class], version = 2)
abstract class AppDatabase: RoomDatabase() {
    abstract fun userDao(): UserDao

    companion object {
        @Volatile private var INSTANCE: AppDatabase? = null

        fun getInstance(context: Context): AppDatabase {
            return INSTANCE ?: synchronized(this) {
                Room.databaseBuilder(
                    context.applicationContext,
                    AppDatabase::class.java,
                    "user_database"
                ).fallbackToDestructiveMigration(true).build().also {
                    INSTANCE = it
                }
            }
        }
    }
}
```

Falls aber eine existiert, wird diese einfach zurückgegeben.
