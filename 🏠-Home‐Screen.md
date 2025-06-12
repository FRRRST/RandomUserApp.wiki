# 📓 Einleitung

Im Folgenden wird genaustens die Implementierung des Home-Screens erläutert.

 ## 🟢 Imports

Folgende Imports wurden genutzt:

```kotlin
import androidx.compose.foundation.clickable
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.navigation.NavController
import androidx.compose.foundation.layout.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.SpanStyle
import androidx.compose.ui.text.TextStyle
import androidx.compose.ui.text.buildAnnotatedString
import androidx.compose.ui.text.font.FontStyle
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextDecoration
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import androidx.compose.ui.text.withStyle
```

Das sind größtenteils UI Imports, um eine moderne UI darstellen zu können.

## 📐 Variablen

Im Home-Screen wurden ausschließlich Variablen definiert, um gewissen Größen in der UI festzulegen, um Hardcoding zu vermeiden:

```kotlin
val paddingTopAppBarUI = 64
val paddingUI = 16
val noPaddingUI = 0
val fontSizeBig = 48
val fontSizeMedium = 16
val fontSizeSmall = 14
```

## 🏗️ Scaffold

Im Scaffold wurde eine _**topBar**_ definiert, die in der App den Titel abbilden soll.

Hierfür wurde der _**topBar**_ ein _**Column**_ gegeben, da eine _**TopAppBar**_ den Text in der zweiten Zeile abgeschnitten hätte:

```kotlin
Scaffold(
    topBar = {
        Column(
            modifier = Modifier
                .fillMaxWidth()
                .padding(top = paddingTopAppBarUI.dp, bottom = paddingUI.dp),
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            Text(
                text = "Willkommen",
                fontSize = fontSizeBig.sp,
                fontWeight = FontWeight.Bold,
            )
            Text(
                text = "Random User App",
                fontSize = fontSizeMedium.sp,
                fontStyle = FontStyle.Italic,

                color = Color.Gray
            )
            Text(
                text = "von Csongor Olah",
                fontSize = fontSizeMedium.sp,
                fontStyle = FontStyle.Italic,

                color = Color.Gray
            )
        }
    }
)
```

## 🖱️ Buttons

Innerhalb des _**Scaffolds**_, sind 3 Knöpfe zur Navigation definiert.

Jeder Knopf ist genau gleicht aufgebaut:

```kotlin
Button(
    onClick = {navController.navigate("create_user")},
    colors = ButtonDefaults.buttonColors(
        containerColor = SRHOrange,
        contentColor = Color.White
    ),
    modifier = Modifier.fillMaxWidth()
    ) {
        Text("User anlegen")
    }
)
```

In dem _**onClick**_ Parameter wird die nächste Route an den _**navController**_ weitergegeben.

Es werden dann noch die Farben, sowie die _**Modifier**_ konfiguriert.

Das einzige, was sich bei den Knöpfen unterscheidet ist die Route und der Text des Knopfes.

## 🔗 Hyperlink

Um in die Einstellungen zu kommen, muss der User einen Hyperlink anklicken.

Hierfür wurde _**buildAnnotatedString {}**_ genutzt, welcher einer val _**annotatedText**_ zugewiesen wird:
```kotlin
val annotatedText = buildAnnotatedString {
    pushStringAnnotation(tag = "SETTINGS", annotation = "settings")
    withStyle(
        style = SpanStyle(
            color = SRHOrange,
            fontSize = fontSizeSmall.sp,
            textDecoration = TextDecoration.Underline
        )
    ) {
        append("Einstellungen")
    }
    pop()
}
```

Dieser String wird dann in einem Text-Element als Text definiert:
```kotlin
Text(
    text = annotatedText,
    modifier = Modifier
        .align(Alignment.BottomStart)
        .padding(paddingUI.dp)
            navController.navigate("settings")
        },
    style = TextStyle.Default
)
```