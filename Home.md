Download und Installation.

1. Download zip (der grüne Knopf)
2. Entpacke zip zu einem Ordner deiner Wahl
3. Öffne Vscode, das Programm hier https://code.visualstudio.com/
4. in Vscode, öffne diesen Ordner (anstatt Datei öffnen, kann man direkt ganze Ordnerstrukturen öffnen)

![image](https://github.com/Shirhix/Cyberspace/assets/78643141/c989faa5-0096-4c20-93b6-4ed97d1c3146)

5. Öffne ein Terminal in vscode

![image](https://github.com/Shirhix/Cyberspace/assets/78643141/1b8ff18f-f1a3-4525-a313-7fba131f4d07)

6. Gehe zum Terminal unten und führe den Befehl `npm install` aus
7. der Order node_modules sollte nun zweimal vorkommen, einmal unter dem Projektnamen und noch einmal im Ordner Public
8. falls er nicht in Public aufgetaucht ist, nochmals zum Terminal gehen und eingeben `cd .\public\` dann nochmals `npm install`

Um den Code auszuführen im Dev Modus, schreibst du im Terminal `npm run dev`, 
dass geht nur wenn der momentane cd (current directory) in "public" ist. Um dahin zu kommen, verwende den command cd wie in Punkt 8.
Ein Link im Terminal führt zum Browser, welches den Code auf dem Localhost mit Port 5173 laufen lässt.
http://localhost:5173/

Um den Server laufen zu lassen, schreibst du in einem neuen Terminal `node server.js`,
dass geht nur wenn der momentane cd in "projectCS" ist. Um dahin zu kommen, verwende den command `cd ..` (erhöht cd um eine Ebene).
Danach sollte eine Meldung kommen `Server is up on port 3000`, 
Diesmal wird kein Link gepostet, der Code wird trotzdem auf dem Localhost mit Port 3000 ausgeführt. 
http://localhost:3000/

Um ein Build zu machen, schreibst du im Terminal `npm run build`. Unter public für das Clientpaket,
Es packt alle nötigen Daten in den Ordner /Public/dist/ 

Hinweise:
- es sind einige Daten in dieser Version ungenutzt. Alles hängt davon ab im Code, siehe Imports. Es befinden sich Objekte wie die Rondelmaschine, den Cyberspace und Andere in dem Projekt. Grund dafür ist, alle Arbeiten die ich bei Medi-lab gemacht habe sind in diesem Projekt. 

Bei Fragen einfach melden, Gruss Simon.