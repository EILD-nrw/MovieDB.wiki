
| Attribut     |        Datentyp        | Beschreibung                               |
|--------------|------------------------|--------------------------------------------|
| ID           |  NUMBER(8) PRIMARY KEY | ID als Primärschlüssel                     |
| Firstname    |  VARCHAR2(128)         | Vorname                                    |
| Lastname     |  VARCHAR2(128)         | Nachanme                                   |

Über die Tabelle PersonMoive wird eine n:m-Beziehung zur Tabelle Movie realisiert.