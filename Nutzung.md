# 📱  Nutzung der Features

Auf dieser Seite werden sowohl alle Features aufgezählt, sowie die Nutzung dieser Features erklärt.

## 📃 Feature Liste
* Beziehen von zufälligen Nutzerdaten über eine Web-API
* Zuweisung eines QR-Codes pro User
* User Übersicht Screen
* User Detailansicht Screen
* Kamera-Screen
* Settings-Screen
* Nutzung einer lokalen Datenbank (SQLite)
* Unterstützung von mindestens 10 Usern
* Nutzung von JSON als Format für den Datenbezug
* Deserialisierung der JSON-Antworten
* Implementierung von Routinen für den Datenbankzugriff
* Speichern der abgerufenen Daten in der Datenbank
* Manuelles Hinzufügen von Usern
* Möglichkeit der Bearbeitung von vorhandenen User-Daten
* Ein selektierbares Overlay wird beim Scannen des QR-Codes angezeigt
* Datenbank leeren (über den Settings-Screen)
* Datenbank füllen (über den Settings-Screen)
* Sortieren der User auf- und absteigend nach Vor- und Nachnamen


## 🏠 Home-Screen

Im Home-Screen hat man die Option einen User manuell anzulegen, zur User Übersicht zu wechseln, in den Kamera-Screen zu springen oder in die Einstellungen zu gehen.

![image](https://github.com/user-attachments/assets/494ddbfb-4ca3-4b15-bba6-5c529f26ea2e)
> Der Home-Screen

## ⚙️ Settings-Screen

Im Settings-Screen kann unter anderem eine beliebige Anzahl an zufälligen Usern über eine Web-API zu beziehen.

![image](https://github.com/user-attachments/assets/fa02ec07-5f86-4fbb-b75c-d2e616a80aaf)
> Datenbank befüllen

Zudem kann man auch die Datenbank leeren und in den Admin Modus wechseln.

![image](https://github.com/user-attachments/assets/0630d14f-3a14-458f-a8d8-28772fa3e82a)
> Der Settings-Screen

## 📷 Kamera-Screen

Im Kamera-Screen kann man QR-Codes der User einscannen.

Beim scannen erscheint ein Overlay Panel neben dem QR-Code, auf dem alle Userinformationen dargestellt werden.

Man kann dieses Panel anklicken, um zur Detailseite des Users zu gelangen.

![image](https://github.com/user-attachments/assets/c8ed3d6e-760c-4b27-8afe-ee82f0f11afe)
> QR-Scanner Panel

## 💻 User manuell anlegen

Über diesen Screen kann man ein Formular ausfüllen, um einen User manuell anzulegen.

![image](https://github.com/user-attachments/assets/dcca1542-b811-4ec6-915d-7457309e5c02)
> Das Formular zur Anlage

Damit die Tastatur das Formular nicht überdeckt, kann man über den "Weiter" Knopf auf der Tastatur direkt zum nächsten Feld springen.

![image](https://github.com/user-attachments/assets/5f26bb7d-dc47-44f7-ae22-6f8316514f13)
> Knopf zum Weiterspringen

## 📋 User Übersicht

In der User Übersicht hat man die Möglichkeit alle User einzusehen, nach bestimmten Usern zu suchen und nach Usern zu sortieren.

Wenn man auf einen User klickt, gelangt man zur Detailseite.

![image](https://github.com/user-attachments/assets/69f0a7f0-f295-41ac-b9b6-d10511da93fa)
> User Übersicht

![image](https://github.com/user-attachments/assets/d2e5d554-605e-4784-ba3e-6772dd67b280)
> Sortierung

## 🔍 User Details
In den User Details kann man die öffentlichen Userinformationen, sowie den QR-Code einsehen.

![image](https://github.com/user-attachments/assets/dcf1f6d4-822d-481f-a2d9-c89c8aeb7a50)
> User Details

![image](https://github.com/user-attachments/assets/19aa5e2a-413d-46d5-a899-39e259657ac7)
> QR-Code

Befindet man sich im Admin Modus, kann man alle Userdaten bearbeiten, indem man die Userinformationen anklickt.

![image](https://github.com/user-attachments/assets/0aa7db05-e152-4a5d-85d7-29cd576c337f)
> Bearbeitung von Userdaten
