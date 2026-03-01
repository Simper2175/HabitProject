# HabitProject
Gestor d’Hàbits


Descripció del projecte:

Aquest projecte és una aplicació desenvolupada en Kotlin que permet crear i gestionar hàbits 

personals. L’objectiu és ajudar l’usuari a mantenir constància en les seves rutines i fer un

seguiment senzill del seu progrés. L’aplicació permet afegir hàbits, marcar-los com completats i

consultar un resum bàsic de l’evolució. També incorpora un sistema simple de punts per afegir

un component de motivació.

Objectiu principal:

Oferir una eina senzilla i útil perquè l’usuari pugui controlar els seus hàbits diaris, setmanals o 

mensuals, i veure si realment està complint els seus objectius.

Funcionalitats del MVP

Crear hàbits amb nom i freqüència.

Marcar hàbits com completats.

Mostrar un resum bàsic del progrés.

Assignar punts simples per cada hàbit completat.

Guardar i carregar dades en JSON.

Estructura del projecte:

El projecte està organitzat en diferents carpetes per separar la lògica, les dades i la interfície:

model: conté les classes principals del domini, com Habit i les seves variants (HabitDiari, 

HabitSetmanal, HabitMensual).

repository: gestiona la lectura i escriptura de dades, especialment el fitxer JSON.

viewmodel: conté la lògica que connecta les dades amb la interfície i gestiona els canvis.

ui: inclou les pantalles i components visuals que utilitza l’usuari.

data: carpeta on es desa el fitxer JSON amb la informació dels hàbits.

Tecnologies utilitzades:


Kotlin

Persistència en JSON

Arquitectura basada en models, repositoris i viewmodels
