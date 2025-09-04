# Echo por: brayan stid cortes lombana

## ficha: 2901817

## Fecha: 04/09/2025

## dudas o preguntas: <bscortes40@soy.sena.edu.co>

## Manual: Activación de cuenta figma (Education)

Este documento describe, paso a paso, cómo activar la cuenta de Figma para estudiantes/educación usando las capturas de pantalla incluidas en esta carpeta.

### Resumen rápido

- Objetivo: Obtener acceso a Figma a través del programa educativo (students/education) para el uso de herramientas de diseño y prototipado.

- Resultado esperado: poder combinar el copilot con el figma y agilizar el proceso de creación del frontend a través del servicio de mcp que ofrece los mismos.

## Paso a paso con imagenes

1) Acceder a Figma education e iniciar sesión con tu cuenta de figma atarves de este [link](https://www.figma.com/education/).

    ![Iniciar sesión en Figma](./inicio_figma.png)

    - despues le precinas al boton de consige una verificacion

    -Relleanr los respectivos formularios con los datos personales y de la institucion educativa
    ![Formulario y adjuntar prueba 1](./verificacion_1.png)
    ![Formulario y adjuntar prueba 1](./verificacion_2.png)
    ![Formulario y adjuntar prueba 1](./verificacion_3.png)
    ![Formulario y adjuntar prueba 1](./verificacion_4.png)
    ![Formulario y adjuntar prueba 1](./verificacion_5.png)
    ![Formulario y adjuntar prueba 1](./verificacion_6.png)

    - despues de haber echo todo el proceso te dara acceso o se te activara la cuenta de figma education.

    nota: haz el formulario lo mas rapido que puedas ya que hay una parte del figma que hay que saltarse que es la validacion del carnet estudiantil, en caso de que no cuentes con el carte estudiantil puedes adjuntar un documento que acredite tu condicion de estudiante o educador o podrias subir el mismo carnet que hiciste en el paso de github copilot.

2) Tener instalado el figma desktop (obligatorio para usar el copilot integrado con el mcp) [link de descarga](https://www.figma.com/downloads/).

    - despues de descargarlo lo instalas y inicias sesion con tu cuenta de figma. iras a la seecion de teams.

    ![Formulario y adjuntar prueba 1](./figma_1.png)

    - vas a ver que tienes la cuenta de figma education activada y lista para activar el plan education.

    ![Formulario y adjuntar prueba 1](./figma_2.png)

    - para actualizar el plan a education, vas a la seccion que dice free y seleccionas el plan education.

    ![Formulario y adjuntar prueba 1](./figma_3.png)

    - despues de eso te aparecera un mensaje que dice tipo de plan estas activando y cuanto te valdra en este caso como es education es completamente gratis.

    ![Formulario y adjuntar prueba 1](./figma_4.png)

    - despues de eso te aparecera un mensaje que dice que ya tienes el plan education activado se vera reflejado en el indice de cambio de free a edu.

    ![Formulario y adjuntar prueba 1](./figma_5.png)
    ![Formulario y adjuntar prueba 1](./figma_6.png)

    - ahora ingresamos a los proyectos recientes y escojemos el que deseamos para usar junto al copilot si no eres el dueño del proyecto debes de hacer una copia (duplicarlo) y moverlo a la seccion de teams donde tienes el plan education activado.
    ![Formulario y adjuntar prueba 1](./figma_7.png)

    - despues de ingresar al proyecto te pedira que configures el tipo de modo en el que se ejecuta el dev mode lo configuras a tus gustos y listo.
    ![Formulario y adjuntar prueba 1](./figma_8.png)

    ![Formulario y adjuntar prueba 1](./figma_9.png)

    - despues de eso vas a la seccion de plugins y buscas el plugin de mcp (figma) y lo instalas. [link del plugin](https://code.visualstudio.com/mcp).

    ![Formulario y adjuntar prueba 1](./figma_10.png)

    - la sigiente extencion es para abrir los proyectos en modo dev desde el visual estudio code

    ![formulario y adjuntar prueba 1](./figma_11.png)

    -para esto tendras que iniciar sesion en tu cuenta que tenga los beneficios de education activados.

    ![formulario y adjuntar prueba 1](./figma_12.png)

2) Activacion del mcp para hacerlo funcionar con el copilot

    - abre el chat de copilot en el modo agente veras en la parte derecha de ese modo un pequeño servidor o llaves que te dira algo de mcp lo activas para que despues se convine con el copilot en el modo agente y te pueda generar una vista completa si tu qieres pero recuerda que esto es un arma de doble filo.

    ![formulario y adjuntar prueba 1](./figma_13.png)

    - ahora vamos a dirigirnos a figma desktop para activar el servicio mcp y que pueda funcionar con copilot en modo agente y te pueda replicar lo que tengas en el figma tal cual esta.
    nota: recuerda ponerlo en modo dev para que se habilite las fuciones de mcp.

    ![formulario y adjuntar prueba 1](./figma_14.png)

    - en le menu derecho vamos a dirigirnos a la seccion de plugins y seleccionamos mcp y le damos en start server.

    ![formulario y adjuntar prueba 1](./figma_15.png)

    - despues nos mostrara un pequeño mensaje encima del la barra de las opcciones de diseño que dice que el servidor de mcp esta activo y corriendo en el puerto 3845.

3) activacion en vscode de figma y copilot en modo agente 

    - ahora vamos a visual estudio code y abrimos el proyecto que queremos que el copilot nos genere el codigo html css y js.

    - nos dirigimos a la llave del copilot y se nos desplegara una configuraciones y buscamos figma y en el mcp le damos en la configuracion y nos abrira un json de configuracion y le damos a iniciar el mcp de figma.

    ![formulario y adjuntar prueba 1](./figma_13.png)
    ![formulario y adjuntar prueba 1](./figma_16.png)
    ![formulario y adjuntar prueba 1](./figma_17.png)

4) uso del mcp con copilot en modo agente
    - ahora en el chat de copilot le ponemos un buen prompt y le decimos que es lo que deseamos que nos haga y para ello antes tenemos que seleccionar en el figma desktop el area que queremos que nos replique en codigo.

    ![formulario y adjuntar prueba 1](./figma_18.png)
5) generacion del codigo y uso del mcp con copilot en modo agente

    - para darle la instruccion a copilot y le permitamos acceder a nuestro figma tendremos que poner al inico de mensaje esta instruccion:

    ![formulario y adjuntar prueba 1](./figma_19.png)
    
    - y listo el copilot nos generara el codigo que le pedimos en el prompt y lo hara tal cual como esta en el figma puedes pedirle que te genere pedsos o pequeños elementos o en si una pagina vista completa pero ten en cuenta que tendremos que revissar y validar que fue lo que genero.

## Conclusión

Siguiendo estos pasos, podrás activar tu cuenta de Figma Education y aprovechar las herramientas avanzadas de diseño y prototipado que ofrece Figma, además de integrar el servicio MCP con GitHub Copilot para mejorar tu flujo de trabajo en el desarrollo frontend.

te recomiendo que sigas explorando el uso de el mcp pero usalo de manera responsable y no le pidas que te haga cosas muy complejas ya que no siempre te las va a generar bien y tendras que hacer ajustes manuales.
