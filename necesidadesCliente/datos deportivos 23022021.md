**REFERENCIAS**

\url{https://16khs695mehu6grk1ykq.institutomilitar.com/Requisitos%20Datos%20Deportivos.docx}
\url{https://github.com/DptoSIC/DatosDeportivos}

**REQUISITOS FUNCIONALES**


   1. CRUD de datos deportivos (eventos)
       1. Sucesos: goles, tarjetas, corners, averías, expulsiones
       1. identificador
       1. fecha y hora
       1. participantes
   1. Uno de los orígenes de los datos será a través de ficheros de texto plano
       1. Desde el sitio \url{http://www.football-data.co.uk/}
   1.  Se almacenarán los datos sobre ficheros de texto plano, bases de datos relacionales y BDs NoSQL (Plataformas como Firebase o Mongo DB,...)
   1. Uno de los orígenes de los datos será a través de datos de las casas de apuestas5. Los usuarios podrán exportar cualquiera de los datos guardados (por ahora tomemos que son eventos) en el sistema a diferentes formatos:
    5.1. CSV.
    5.2. JSON.
    5.3. XML.
    5.4. etc.
 6. Los usuarios podrán realizar consultas.
    6.1. ver los resultados de un determinado evento.
    6.2 filtrar resultados para un determinado participante.
    6.3. Los datos podrán ordenarse de acuerdo con el criterio del usuario.
    6.4. Se ofrecerán consultas predefinidas.
    6.5. Los usuarios podrán configurar sus propias consultas.
7. El sistema podrá generar estadísticas sobre los eventos/sucesos:
    7.1. filtrar por diversos factores (fechas, sucesos...)
     
**REQUISITOS NO FUNCIONALES**

   * El sistema tendrá una Interfaz fácil e intuitiva para los usuarios (un usuario novato certificará usabilidad).
   * Será multiplataforma/multidispositivo (pc, movil...)
   * Cumplirá la normativa de Protección de Datos Personales y privacidad del usuario


**underlineOBJETIVO DE TODO ESTOunderline**: **Producto Mínimo Viable (MVP)** \url{https://es.wikipedia.org/wiki/Producto\_viable\_m%C3%ADnimo}
       
***        PREGUNTAS PARA EL CLIENTE***

   * **       Obtención de datos:**        ¿necesita solo datos históricos o también en vivo? Puede acarrear costes de acceso a los datos.
             Re: Histórico es suficiente.
        ¿Los datos se podrán cargar manualmente? En caso afirmativo informar del incremento del precio.
             Re: Todos.
        ¿Que eventos y sucesos se quieren almacenar y datos de cada uno?
             Re: De momento solo fútbol de las ligas que aparecen en \url{http://www.football-data.co.uk/}
              por ahora le interesa el resultado, empates en una jornada concreta en una liga concreta
              tres años para atrás de datos
        ¿Que datos se almacenarán en BBDD relacionales y cuales en ficheros?
             Re: sería una BBDD relacional, pero difícilmente será gratis.
       

   * **        Consultas:**        ¿Que tipo de consultas pueden configurar los usuarios, seleccionando datos concretos?
               ¿hay algunas fijas?, ¿cuales son las predefinidas?
               Re: consultas por jornadas (numero de goles y resultados)
        ¿Que tipo de estadísticas quiere obtener?
            Re: estadísticas del numero de partidos ganados, perdidos y empatados de la jornada actual y goles totales.
            históricos de medias por liga y  por jornada del numero de partidos ganados, perdidos, empatados y goles totales.
                    

   * **        Exportación de los datos:**         
   *     Sobre los formatos de exportación, ¿fijamos que solo sean CSV, JSON y XML? Lo más común en este tipo de páginas es csv
   *          
   * **         Perfiles de uso de la aplicación:**        ¿Se van a crear diferentes perfiles de usuario? --> premium plus, premium normal, usuario normal, administrador, etc.. Que características desea que diferencien a cada tipo de usuario? Las consultas irán diferenciadas por tipo de usuario o serán genéricas?
        

   * **        Integración externa con otras Apps:**        ¿Va a querer integrarse con algún otro producto? ¿Es necesario que cuente con algún tipo de software especifico? ¿Se sabe donde se va a montar el software a desarrollar ?
                

   *    **     Datos sobre usuarios:**
           * ¿Qué tipos de datos se almacenarán de los usuarios? ¿Sólo se registrarán con nombre y contraseña o se pedirá más datos de carácter personal? De hacerlo hay que tener en cuenta la LOPD.        

   *    **     Presentación de datos y estética de la App/Web:**
       * - Estética (iconos, imágenes, menús). 
       * - Paginas principal y secundarias. ¿Que muestran? Pagina principal de selección de liga. Datos por jornadas, datos 1 X 2. Estadística de empates en una jornada.
       *         ***        POSIBILIDADES DE AMPLIACIÓN DE LA PAGINA.***

   * **         Apuestas:**        ¿Que casas de apuestas?
        ¿divisa que va a realizar las apuestas?
        ¿Se permite apostar con crédito?
        ¿Hay algún tipo de bonus de bienvenida?
        ¿Quién hace certificado de retenciones fiscales anuales?
