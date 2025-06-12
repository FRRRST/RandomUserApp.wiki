# 🎯 Main Activity
Auf dieser Seite wird gezeigt, wie genau alle Composables in Main Activity eingebunden sind und wie die Navigation abläuft.

## 🔧 Setup

Nachdem **_enableEdgeToEdge()_** gesetzt wird, muss in **_setContent{}_** zunächst ein navController definiert werden, der später genutzt wird, um die Navigation zwischen den Screens zu regeln.

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            val navController = rememberNavController()
        }
    }
}
```

Danach können über einen _**NavHost**_ der Start-Screen definiert werden und alle composables hinzugefügt werden:

```kotlin
NavHost(navController = navController, startDestination = "home") {..}
```

## 🗺️ NavHost composables

### 🏠 Home-Screen

Der Home-Screen wird einfach über ein **_composable() {}_** hinzugefügt:

```kotlin
composable("home") { HomeScreen(navController) }
```

### 📋 User Overview

Damit die User Übersicht richtig funktioniert, werden noch alle User aus der Datenbank und ein _**userOnClick**_ Event als Parameter mitgegeben.

Dieses Event wird dann später genutzt, um auf die richtige User Detailseite zu navigieren.

```kotlin
composable("user_overview") {
                    val context = LocalContext.current
                    val db = remember { AppDatabase.getInstance(context)}
                    val dao = remember {db.userDao()}

                    val users by produceState(initialValue = emptyList<User>()) {
                        value = dao.getAll()
                    }

                    UserOverviewScreen(
                        navController = navController,
                        users = users,
                        onUserClick = {user ->
                            navController.navigate("user_detail/${user.id}")
                        }
                    )

                }
```

### 🔍 User Detail

In der Route dieses Screens wird noch die User ID als Route mitgegeben.

Dadurch kann dieser Screen für jeden User wiederverwendet werden.

Um einen globalen State zu vermeiden, wird die User ID aus dem _**backStackEntry**_ geholt.

Durch _**LaunchedEffect{}**_ müssen die Userdaten nur einmalig geladen werden.

```kotlin
 composable(
                    "user_detail/{userId}",
                    arguments = listOf(navArgument("userId") {type = NavType.IntType})
                ) { backStackEntry ->
                    val userId = backStackEntry.arguments?.getInt("userId") ?: return@composable
                    val context = LocalContext.current
                    val db = remember { AppDatabase.getInstance(context)}
                    val dao = remember {db.userDao()}

                    var user by remember { mutableStateOf<User?>(null)}

                    LaunchedEffect(userId) {
                        user = dao.getUSerById(userId)
                    }

                    user?.let {
                        UserDetailsScreen(navController = navController, userId = it.id)
                    }
                }
```

### 📷 QR-Scanner

Der QR-Scanner wird einfach über ein **_composable() {}_** hinzugefügt:

```kotlin
composable("qr_scanner") { QRScannerScreen((navController)) }
```

### ⚙️ Settings

Der Settings-Screen wird einfach über ein **_composable() {}_** hinzugefügt:

```kotlin
 composable("settings") { SettingsScreen(navController) }
```

### 💻 Create User

Dem Create User Screen wird noch ein snackbarHostState mitgegeben:

```kotlin
composable("create_user") {
                    val snackbarHostState = remember { SnackbarHostState() }
                    CreateUserScreen(navController, snackbarHostState)
                }
```

### ✔️ Gesamter NavHost

Jetzt ist der NavHost komplett und damit Main Activity abgeschlossen:

```kotlin
NavHost(navController = navController, startDestination = "home") {
                composable("home") { HomeScreen(navController) }
                composable("user_overview") {
                    val context = LocalContext.current
                    val db = remember { AppDatabase.getInstance(context)}
                    val dao = remember {db.userDao()}

                    val users by produceState(initialValue = emptyList<User>()) {
                        value = dao.getAll()
                    }

                    UserOverviewScreen(
                        navController = navController,
                        users = users,
                        onUserClick = {user ->
                            navController.navigate("user_detail/${user.id}")
                        }
                    )

                }
                composable(
                    "user_detail/{userId}",
                    arguments = listOf(navArgument("userId") {type = NavType.IntType})
                ) { backStackEntry ->
                    val userId = backStackEntry.arguments?.getInt("userId") ?: return@composable
                    val context = LocalContext.current
                    val db = remember { AppDatabase.getInstance(context)}
                    val dao = remember {db.userDao()}

                    var user by remember { mutableStateOf<User?>(null)}

                    LaunchedEffect(userId) {
                        user = dao.getUSerById(userId)
                    }

                    user?.let {
                        UserDetailsScreen(navController = navController, userId = it.id)
                    }
                }
                composable("qr_scanner") { QRScannerScreen((navController)) }
                composable("settings") { SettingsScreen(navController) }
                composable("create_user") {
                    val snackbarHostState = remember { SnackbarHostState() }
                    CreateUserScreen(navController, snackbarHostState)
                }
                
            }
```