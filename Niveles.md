# Niveles  
  
Un nivel terminara cuando todos los enemigos sean destruidos o ya no aparezcan en pantalla.  

El juego está diseñado para que se puedan añadir nuevos modelos siguiendo está estructura JSON: 
  
`{
  "background": "bg1.png",
  "animations": [],
  "enemies": [
    { "delay": 5, "type": "ASTEROID" },
    { "delay": 2, "type": "KAMIKAZE" },
    { "delay": 3, "type": "ASTEROID" },
    { "delay": 3, "type": "GUN_TURRET" },
    { "delay": 4, "type": "GUN_TURRET" },
    { "delay": 4, "type": "GUN_TURRET" },
    { "delay": 2, "type": "FIGHTER_SQUADRON" },
    { "delay": 4, "type": "GUN_TURRET" },
    { "delay": 4, "type": "GUN_TURRET" },
    { "delay": 2, "type": "FIGHTER_SQUADRON" },
    { "delay": 5, "type": "GUN_TURRET" },
    { "delay": 2, "type": "KAMIKAZE" },
    { "delay": 3, "type": "GUN_TURRET" },
    { "delay": 5, "type": "GUN_TURRET" },
    { "delay": 3, "type": "FRIGATE" },
    { "delay": 3, "type": "FRIGATE" }
  ],
  "powerUps": [
    { "delay": 20, "type": "SHIELD" },
    { "delay": 5, "type": "HEALTH" },
    { "delay": 15, "type": "SHIELD" }
  ],
  "music": "DavidKBD-Cosmic-Pack-05-Stellar-Confrontation-full.ogg"
}`  
  
## Background  
  
Especificar el nombre y extension de la imagén que se quiera para fondo de ese nivel, tiene que estar guardada en la ruta assets/background.  
Una imagen muy pequeña puede hacer que malfuncione el fondo, que se vean saltos o bien que muestre partes en negro, se recomiendan imagenes 1024x1024.  
  
## Animaciones  
  
Está sin implementar, sería para incorporar animaciones en el background.  
  
  
## Lista de enemigos  
  
Un objeto con el tipo de enemigo que se quiere generar y cuantos segundos van a tardar en aparecer desde el comienzo del nivel en el caso del primer enemigo o cuantos segundos desde la aparición del enemigo anterior en la lista en el caso del resto.  
  
## Power ups  
  
Siguen el mismo esquema que los enemigos, el tiempo en segundos que van a tardar en generarse y el tipo de power up.  
  
## Música  
   
La canción que va a sonar en el nivel, nombre del archivo con la extensión, los formatos admitidos son .mp3, .ogg y .wav.  
El archivo tiene que estar guardado en la ruta /assets/music  
  
