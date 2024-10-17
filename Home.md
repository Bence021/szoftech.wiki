Welcome to the szoftech wiki!

## Git Bash parancsok:

$ `git config user.name "<name>"` : commitoknál a név beállítása

$ `git config user.email "<email>"` : commitoknál az email beállítása

## Maven parancsok:

- `mvn -version` : kiirja a verziót (mvn látható ha elérési út helyesen be van állítva) 

- `mvn compile` : Build de csak a fordítás, tesztek nincsenek és nem futtat. Lefordítja a Java forrásfájlokat a megfelelő függőségekkel együtt. Ez a ázis biztosítja, hogy a kód futtatásra készen legyen, de nem futtatja le a teszteket és nem készít JAR fájlt.

- `mvn test` : tesztek lefuttatása compile után!

- `mvn test -e` : tesztek lefuttatása compile után és log (debuggolásnál nagyon hasznos ha FAILED lesz valami)!

- `mvn package` : futtatható állomány létrehozása automatikus tesztekkel ha vannak, teszteket nem futtat direktben (JAR-ba csomagolás stb...) A projekt fordítása után egy futtatható vagy telepíthető csomagot készít (például JAR vagy WAR fájlt, a projekt típusától függően)
- `mvn package -DskipTests` : ugyan az csak nem futtat teszteket...

