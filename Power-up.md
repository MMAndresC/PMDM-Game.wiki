# Power up  
  
Los power ups aparecerán en momentos de la partida, giran y se desplazan hacia abajo de la pantalla hasta desparecer, para cogerlos el jugador tiene que pasar por encima e inmediatamente se aplicara su efecto.  
En su efecto no es acumulativo por lo que en el caso que no tengan ningún efecto sobre el jugador se sumaran puntos a su puntuación. 
Los efectos que permanezcan activos se mostraran en la UI del jugador, para más información consultar el apartado de [jugador (Ranger)](https://github.com/MMAndresC/PMDM-Game/wiki/Jugador-(Ranger)).   
 

## Restaurar vida  
  
![Powerup-Health](https://github.com/user-attachments/assets/5d397170-5963-4021-b7d1-aeb711bd01c2)
  
Inmediatamente el jugador recupera toda su barra de salud, en el caso de tenerla llena NO sumara una vida, sumara puntos extra.  
  
## Extra daño (Doble cañón)  
  
![Powerup-Damage](https://github.com/user-attachments/assets/1216ee5d-b4df-4268-9a75-e9784cbab5ba)
  
El jugador tendrá doble disparo, es un efecto que permanecerá hasta el final de la partida.  
  
## Escudo  
  
![Powerup-Shield](https://github.com/user-attachments/assets/96399a8c-c22d-4f34-9138-d51845ecd48c)
  
El jugador ganara un escudo que aparecerá alrededor, evitara todo daño a la vida del jugador mientras este activo.  
El escudo tiene puntos de vida por lo que desaparecerá cuando los disparos enemigo lo hayan reducido a 0 o al chocar con un enemigo.  
Recoger un power up de escudo cuando se tiene uno activo recuperara la vida completa del escudo en el caso que ya estuviera dañado o sumara puntos extra en el caso que estuviera intacto.