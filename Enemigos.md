# Enemigos  
    
Hay seis tipos de enemigos implementados, con distintos tipos de ataque y munición, una colisión directa con un enemigo es destrucción directa del enemigo excepto el Dreadnought que pierde 100HP.  
No hay daño por fuego amigo, ni daño por colisión entre enemigos.   
  
## Asteroide  
  
![Asteroid1](https://github.com/user-attachments/assets/4061dcea-b5d9-4304-9005-09abc62e33bf)
  
Se desplaza de un lado a otro de la pantalla en grupos de diez.  
  
## Kamikaze  
  
![Kamikaze](https://github.com/user-attachments/assets/49183416-40b2-4935-9f39-4546066376cd)
  
Su objetivo es autodestruirse contra el jugador, lo perseguirá hasta ser destruido.  
  
## Escuadrón de fighters  
  
![Enemy-Fighter-Idle](https://github.com/user-attachments/assets/026157ed-d30f-4cf0-8c3d-6b1df03f3714)
  
Van en grupos de tres, el fighter central siempre se mantendrá en la coordenada x del jugador y aunque alguno de ellos sea destruido, mantendrán la formación.  
Los tres disparan simultáneamente contra el jugador.  
  
## Torreta  
   
![gunTurret](https://github.com/user-attachments/assets/ad1dbe6c-62a0-4b46-88b6-b4dfa430691d)


Permanecen estáticas mientras lanzan misiles dirigidos contra el jugador, los misiles son los proyectiles del juego que mas daño causan al jugador.  
  
## Fragata  
  
![Frigate-Base](https://github.com/user-attachments/assets/c2345efd-1cd9-4513-9206-c234af8dc331)
  
La fragata es más lenta y pesada, carga un rayo que lanza contra el jugador, el rayo queda suspendido unos segundos lo que provoca que cualquier impacto que tenga el jugador con el provocara daños y es el único ataque que no desaparece después de colisionar con el jugador.  
  
## Dreadnought  
  
![Dreadnought-body1](https://github.com/user-attachments/assets/60a06f98-bb56-45ea-bf53-65b540917143)
 
Es una nave grande pero rápida que se mueve de manera constante y errática por la pantalla.  
Cada disparo produce tres proyectiles en forma de abanico, no provocan mucho daño basan mas su estrategia en inundar la pantalla de proyectiles para ir mermando la vida del jugador.  
El Dreadnought es el único enemigo que no será destruido por colisión con el jugador, en cada choque le quitara 100HP.

