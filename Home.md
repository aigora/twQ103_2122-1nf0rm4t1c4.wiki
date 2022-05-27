![WhatsApp Image 2022-05-27 at 5 57 30 PM](https://user-images.githubusercontent.com/101069400/170785084-15141b60-2643-485a-8640-b1c648d7384a.jpeg)
## Explicación del juego
El usuario entra en el programa pretendiendo entrar en Netflix, pero al introducir sus datos, se abre N3TFL1X, nuestro scaperoom. El juego te lleva a un menú donde podrás elegir el grado de dificultad (cada modo tiene recompensas diferentes). Te harán una serie de preguntas que habrá que responder. Al ir resolviendo correctamente, recibirás pequeñas pistas para adivinar tu nueva contraseña. Si fallas, te irán quitando vidas. Una vez resueltas todas las preguntas o agotadas todas las vidas, llega la hora de introducir la nueva contraseña.

## Guía de uso
Al abrir el programa, se piden los datos del usuario
<img width="876" alt="Captura de pantalla 2022-05-27 a las 23 14 52" src="https://user-images.githubusercontent.com/101069400/170790525-5dfce508-0796-4b38-9d36-9323baa9c8dc.png">

Dichos datos, se comparan con los anteriormente registrados y si el usuario ya existe aparece el siguiente mensaje y se cierra el programa
<img width="428" alt="Captura de pantalla 2022-05-27 a las 23 20 35" src="https://user-images.githubusercontent.com/101069400/170790837-806a5e21-00d1-46b6-a925-884ed72a7f3f.png">

Si, por el contrario, el usuario es nuevo, se imprime la explicación del juego y el menú de inicio.
<img width="1148" alt="Captura de pantalla 2022-05-27 a las 23 22 02" src="https://user-images.githubusercontent.com/101069400/170790963-7d66e0d3-2aa0-4e1e-beae-c91b79e42877.png">

1. MODO FÁCIL:
En el modo fácil aparecerán 7 preguntas tipo test. El jugador recibirá tantas pistas como preguntas acierte. Si falla, perderá una vida y no recibirá pista.
Una vez finalizadas todas las preguntas o las vidas, el jugador tiene una oportunidad para introducir el código. Si falla perderá su cuenta de Netflix. 
<img width="635" alt="Captura de pantalla 2022-05-27 a las 23 28 05" src="https://user-images.githubusercontent.com/101069400/170791557-67cd2552-b77d-4a39-8b28-3e1afd4c0d1f.png">
<img width="563" alt="Captura de pantalla 2022-05-27 a las 23 28 28" src="https://user-images.githubusercontent.com/101069400/170791560-1fa2d8a0-6a06-4ca6-b882-f462754e201a.png">

2. MODO EXTREMO:
El modo extremo tiene 10 preguntas, también tipo test. Al igual que en el modo fácil, por cada respuesta fallida se perderá una vida. Sin embargo, no se obtendrá una pista por cada respuesta acertada. Solo se proporcionarán 5 pistas, en las preguntas impares.
Finalizadas las preguntas o las vidas, el jugador debe introducir cuál cree que es el nuevo código. En caso de fallo, este perderá su cuenta de Netflix, y en caso de acierto obtendrá, además de su cuenta, un mes gratis.
<img width="509" alt="Captura de pantalla 2022-05-27 a las 23 33 28" src="https://user-images.githubusercontent.com/101069400/170792047-ba7af722-3436-406b-9d2e-4aec1c24c030.png">
<img width="756" alt="Captura de pantalla 2022-05-27 a las 23 34 05" src="https://user-images.githubusercontent.com/101069400/170792051-aa5ae99f-11b0-4e3f-ad33-cee2cf5c8acd.png">

3. SALIR DEL JUEGO:
En el caso de querer salir del juego, el usuario deberá responder una última pregunta para confirmar su elección. Si el usuario pulsa 1, estará confirmando su decisión, y perderá la cuenta. Si pulsa 2, el juego le devolverá al menú.
<img width="1133" alt="Captura de pantalla 2022-05-27 a las 23 36 43" src="https://user-images.githubusercontent.com/101069400/170792225-f9bfb502-7069-4f76-bbc0-342121cddcf1.png">

## Explicacion de los ficheros:
Datos usuarios.txt

En este fichero se guardan los datos de los usuarios para comprobar si han sido ya registrados o no. En cada línea se guarda un jugador, primero el nombre y luego la contraseña.
![WhatsApp Image 2022-05-27 at 11 47 34 PM](https://user-images.githubusercontent.com/100795936/170793774-1c187909-59ac-4008-b9f8-13ade6101fc2.jpeg)


Preguntas facil.txt 
Este fichero guarda las 7 preguntas fáciles, divididas en bloques. La primera línea es la primera pregunta, cada una de las opciones en las siguientes líneas y por último la opción correcta. 

Preguntas dificil.txt 
Este fichero guarda las 10 preguntas difíciles, divididas en bloques. Al igual que el fichero de preguntas fáciles, la primera línea es la primera pregunta, cada una de las opciones en las siguientes líneas y por último la opción correcta. 
![WhatsApp Image 2022-05-27 at 11 46 44 PM](https://user-images.githubusercontent.com/100795936/170793711-68b31a20-33c1-4320-9b92-ad9806e21453.jpeg)

Pistas codigo.txt 
Este fichero guarda las 7 pistas por las cuales el usuario tiene que adviniar la contraseña final, divididas en bloques. La primera línea es una combinación de números y la segunda es la descripción de lo bien o mal que están colocados con respecto al último código que tiene que adivinar. 
![WhatsApp Image 2022-05-27 at 11 48 26 PM](https://user-images.githubusercontent.com/100795936/170793771-2989a198-4737-4c3d-93b8-369dabc4cb76.jpeg)

