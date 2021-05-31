|Id Funcionalidad|Id Escenario|Descripción|Reconocimiento|P. E2E|VRT|V. Datos|
|:----|:----|:----|:----|:----|:----|:----|
|Login y búsqueda|01. Busqueda|Búsqueda con más de 255 caracteres| |X|X|X|
|Login y búsqueda|01. Busqueda|Búsqueda carácter vacío| |X|X|X|
|Login y búsqueda|01. Busqueda|Login y búsqueda positiva de post| |X|X|X|
|Login y búsqueda |01. Busqueda|Login y búsqueda positiva de tags| |X|X|X|
|Login y búsqueda|01. Busqueda|Login y búsqueda caracteres asiaticos| |X|X|X|
| PR019|01. Busqueda|Buscar Positivo|X| | | |
| PR020|01. Busqueda|Buscar Positivo|X| | | |
|Crear un posts squedule|02. Gestionar post|Escenario positivo con: Titulo - contenido diferentes de null| |X| |X|
|Crear un posts squedule|02. Gestionar post|Escenario negativo con: Titulo  = null - contenido diferente de null| |X| |X|
|Crear un posts squedule|02. Gestionar post|Escenario negativo con: Titulo = null y  contenido  diferente de null| |X| |X|
|Crear un posts squedule|02. Gestionar post|Escenario negativo con: Titulo - contenido igual a null| |X| |X|
| Crear un post con url youtube|02. Gestionar post|Escenario positivo con: Titulo - url diferentes de null y valido| |X|X|X|
| Crear un post con url youtube|02. Gestionar post|Escenario negativo con: Titulo diferente de  null  - url invalida diferente de null| |X|X|X|
| Crear un post con url youtube|02. Gestionar post|Escenario negativo con: Titulo diferente de null  - url = null| |X|X|X|
| Crear un post con url youtube|02. Gestionar post|Escenario negativo con: Titulo = null  - url diferente de null| |X|X|X|
| Cambiar el nombre del usuario autenticado|02. Gestionar post|Escenario positivo con:  Valor del nombre aleatorio| |X| |X|
| Cambiar el nombre del usuario autenticado|02. Gestionar post|Escenario negativo con: Valor del nombre null| |X| |X|
| Cambiar el nombre del usuario autenticado|02. Gestionar post|Escenario negativo con: Valor del nombre vacío| |X| |X|
| Crear un post y adicionar un Tag|02. Gestionar post|Escenario negativo con: Todos los valores null| |X| |X|
| Crear un post y adicionar un Tag|02. Gestionar post|Escenario negativo con: Título : No null - Contenido = No null - Contenido Tag = null| |X| |X|
| Crear un post y adicionar un Tag|02. Gestionar post|Escenario negativo con: Título : No null - Contenido =  Null - Contenido Tag = null| |X| |X|
| Crear un post y adicionar un Tag|02. Gestionar post|Escenario negativo con: Título : Null - Contenido = No null - Contenido Tag = null| |X| |X|
| Crear un post y adicionar un Tag|02. Gestionar post|Escenario negativo con: Título : No null - Contenido = null - Contenido Tag = No null| |X| |X|
| Crear un post y adicionar un Tag|02. Gestionar post|Escenario negativo con: Título : No null - Contenido = No null - Contenido Tag = No null > 300 caracteres| |X| |X|
| Crear un post y adicionar un Tag|02. Gestionar post|Escenario positivo con: Título : No null - Contenido = No null - Contenido Tag = No null < 300 caracteres| |X| |X|
|Crear post y adicionar un MetaDato|02. Gestionar post|Escenario positivo con: Título = No null - Contenido = No null - Titulo Meta = No null -  Contenido Meta = Not null - Url = conocida no null| |X| |X|
|Crear post y adicionar un MetaDato|02. Gestionar post|Escenario negativo con: Título = null - Contenido = No null - Titulo Meta = No null - Contenido Meta = Not null - Url = conocida no null| |X| |X|
|Crear post y adicionar un MetaDato|02. Gestionar post|Escenario negativo con: Título = No null - Contenido = null - Titulo Meta = No null -  Contenido Meta = Not null - Url = conocida no null| |X| |X|
|Crear post y adicionar un MetaDato|02. Gestionar post|Escenario negativo con: Título = No null - Contenido = Not null - Titulo Meta = Null - Contenido Meta = Not null - Url = conocida no null| |X| |X|
|Crear post y adicionar un MetaDato|02. Gestionar post|Escenario negativo con: Título = No null - Contenido = Not null - Titulo Meta = No Null - Contenido Meta = Null - Url = conocida no null| |X| |X|
|Crear post y adicionar un MetaDato|02. Gestionar post|Escenario negativo con: Título = No null - Contenido = Not null - Titulo Meta = Null - Contenido Meta = Null - Url = conocida no null| |X| |X|
|Crear post y adicionar un MetaDato|02. Gestionar post|Escenario negativo con: Título = No null - Contenido = Not null - Titulo Meta = No Null - Contenido Meta = No Null - Url = null| |X| |X|
|Crear post y adicionar un MetaDato|02. Gestionar post|Escenario negativo con: Título = No null - Contenido = Not null - Titulo Meta = No Null - Contenido Meta = No Null - Url = url no valida| |X| |X|
|05. Crear_post_fecha_previa|02. Gestionar post|Crear post Negativo|X| | | |
|05. Crear_post|02. Gestionar post|Crear post Positivo|X| | | |
| PR003|02. Gestionar post|Filtrar listado de posts Positivo|X| | | |
| PR004|02. Gestionar post|Filtrar listado de posts Positivo|X| | | |
| PR005|02. Gestionar post|Ordenar listado de posts Positivo|X| | | |
| PR006|02. Gestionar post|Ordenar listado de posts Positivo|X| | | |
| PR007|02. Gestionar post|Eliminar post Positivo|X| | | |
| PR008|02. Gestionar post|Eliminar post Positivo|X| | | |
| PR009|02. Gestionar post|Crear post Negativo|X| | | |
| PR011|02. Gestionar post|Subir imágen de post Negativo|X| | | |
| PR012|02. Gestionar post|Subir imágen de post Negativo|X| | | |
|Login y Logout|03. Gestionar staff|Login escenario negativo email vacío| |X| |X|
|Login y Logout|03. Gestionar staff|Login escenario positivo| |X| |X|
|Login y Logout|03. Gestionar staff|Login escenario negativo email invalido| |X| |X|
|Login y Logout|03. Gestionar staff|Login con base de sql injections| |X| |X|
|Login y Logout|03. Gestionar staff|Login escenario negativo password invalido| |X| |X|
|Editar perfil|03. Gestionar staff|Editar perfil positivo| |X| |X|
|Editar perfil|03. Gestionar staff|Editar perfil más de 255 caracteres| |X| |X|
|Editar perfil|03. Gestionar staff|Editar perfil con caracteres JP| |X| |X|
|Editar perfil|03. Gestionar staff|Editar perfil con base de sql injections| |X| |X|
|Editar perfil|03. Gestionar staff|Editar perfil campos vacíos| |X| |X|
|Login|03. Gestionar staff|Login escenario negativo password vacía| |X| |X|
|Login|03. Gestionar staff|Login con contraseña con más de 255 caracteres| |X| |X|
|Login|03. Gestionar staff|Login con email con caracteres diferentes a utf-8| |X| |X|
|Login y actualizar Bio|03. Gestionar staff|Escenario positivo actualizar bio| |X| |X|
|Login y actualizar Bio|03. Gestionar staff|Escenario negativo actualizar bio con más de 255 caracteres| |X| |X|
|Login y actualizar Bio|03. Gestionar staff|Actualizar bio con espacios vacíos| |X| |X|
|Login y agregar perfil Facebook|03. Gestionar staff|Escenario positivo link valido| |X| |X|
|Login y agregar perfil Facebook|03. Gestionar staff|Escenario negativo link invalido| |X| |X|
|Login y actualizar Bio|03. Gestionar staff|Escenario actualizar bio con caracteres asiaticos| |X| |X|
|Login y actualizar email|03. Gestionar staff|Escenario negativo email invalido| |X| |X|
|Login y actualizar email|03. Gestionar staff|Escenario negativo email vacío| |X| |X|
|Login y actualizar email|03. Gestionar staff|email invalido con caracteres asiaticos| |X| |X|
|Login y actualizar website|03. Gestionar staff|Escenario positivo url valida| |X| |X|
|Login y actualizar website|03. Gestionar staff|Escenario negativo url invalida| |X| |X|
|Login y actualizar website|03. Gestionar staff|Escenario  url vacia vacío| |X| |X|
|Invitar Nuevo Usuario|03. Gestionar staff|Escenario positivo donde el correo electrónico es diferente de null| |X|X|X|
|Invitar Nuevo Usuario|03. Gestionar staff|Escenario negativo donde el correo electrónico es válido| |X|X|X|
|01. Login_sin_arroba|03. Gestionar staff|Login Negativo|X| | | |
|01. Login_usuario_no_existente|03. Gestionar staff|Login Negativo|X| | | |
|01. Login|03. Gestionar staff|Login Positivo|X| | | |
|02. Invitar_Personas_error_mail|03. Gestionar staff|Invitar personas Negativo|X| | | |
|02. Invitar_Personas|03. Gestionar staff|Invitar personas Positivo|X| | | |
|07. Revocar_invitacion|03. Gestionar staff|Revocar invitación Positivo|X| | | |
| PR002|03. Gestionar staff|Iniciar Sesion Negativo|X| | | |
| PR015|03. Gestionar staff|Cambiar contraseña Negativo|X| | | |
| PR016|03. Gestionar staff|Cambiar contraseña Positivo|X| | | |
|Adicionar un Texto al link del NAV|04. Gestionar página|Escenario negativo con: Contenido = texto corto | |X| |X|
|Adicionar un Texto al link del NAV|04. Gestionar página|Escenario negativo con: Contenido = texto largo| |X| |X|
|Adicionar un Texto al link del NAV|04. Gestionar página|Escenario negativo con:  Contenido = null| |X| |X|
|Adicionar un Texto al link del NAV|04. Gestionar página|Escenario negativo con:  Contenido = texto undefined | |X| |X|
|Crear Page|04. Gestionar página|Escenario negativo con el título con un valor de null y contenido diferente de null| |X| |X|
|Crear Page|04. Gestionar página|Escenario negativo con título diferente de null y contenido igual a null| |X| |X|
|Crear Page|04. Gestionar página|Escenario negativo  título con  un valor de null y contenido con valor de null| |X| |X|
|Crear page|04. Gestionar página|Escenario positivo con un tíitulo valido y contenido diferente de null| |X| |X|
|Crear page|04. Gestionar página|Escenario negativo con un título con valor mayor a 50 caracteres| |X| |X|
|03. Crear_pagina|04. Gestionar página|Crear pagina Positivo|X| | | |
|03. Crear_pagina_fecha_previa|04. Gestionar página|Crear pagina Negativo|X| | | |
|04. Borrar_pagina|04. Gestionar página|Borrar pagina Negativo|X| | | |
|Editar Tag|05. Gestionar tag|Escenario negativo con título invalido| |X| |X|
|Editar Tag|05. Gestionar tag|Escenario negativo con un título con más de 50 caracteres| |X| |X|
|Editar Tag|05. Gestionar tag|Escenario negativo con descripción con un valor de null| |X| |X|
|Editar Tag|05. Gestionar tag|Escenario negativo con título invalido y una descripción invalida| |X| |X|
|Editar Tag|05. Gestionar tag|Escenario positivo con título valido y descripción valida| |X| |X|
| PR013|05. Gestionar tag|Crear tag Positivo|X| | | |
| PR014|05. Gestionar tag|Crear tag Negativo|X| | | |
|Crear integración |06. Crear integración|Escenario positivo con Nombre de la integración  diferente de null | |X| |X|
|Crear integración |06. Crear integración|Escenario negativo  con Nombre de la integración  igual a null | |X| |X|
|Crear integración |06. Crear integración|Escenario negativo  con Nombre de la integración  con más de 50 caracteres| |X| |X|
|Crear integración |06. Crear integración|Escenario negativo con el nombre de la integración con valores numéricos| |X| |X|
|Crear Integración Slack|06. Crear integración|Escenario negativo con url invalida| |X| |X|
|Crear Integración Slack|06. Crear integración|Escenario negativo con un url con más de 50 caracteres| |X| |X|
|Crear Integración Slack|06. Crear integración|Escenario negativo con username con un valor de null| |X| |X|
|Crear Integración Slack|06. Crear integración|Escenario negativo con url invalida y un username invalida| |X| |X|
|Crear Integración Slack|06. Crear integración|Escenario positivo con url valida y username valido| |X| |X|
|Crear integración con Amp|06. Crear integración|Escenario Positivo amp sin valor| |X| |X|
|Crear integración con Amp|06. Crear integración|Escenario Positivo amp con valor| |X| |X|
|Crear integración con Amp|06. Crear integración|Escenario Positivo amp con valor numérico| |X| |X|
|Crear integración con Amp|06. Crear integración|Escenario Positivo amp con un correo electrónico| |X| |X|
|Cambiar la descripción de la metada del sitio|07. Gestionar diseño|Escenario negativo. Exceder la cantidad de caracteres recomendados, incluyendo saltos de línea| |X| |X|
|Cambiar la descripción de la metada del sitio|07. Gestionar diseño|Escenario negativo. Contenido incluye más información de la permitida| |X| |X|
|Cambiar la descripción de la metada del sitio|07. Gestionar diseño|Escenario positivo. Contenido con valores esperados| |X| |X|
|Cambiar la URL del home|07. Gestionar diseño|Escenario negativo. La URL es un correo| |X| |X|
|Cambiar la información de los metadatos de búsqueda|07. Gestionar diseño|Escenario negativo. Contenido incluye saltos de línea| |X| |X|
|Cambiar la información de los metadatos de búsqueda|07. Gestionar diseño|Escenario negativo. Contenido incluye más información de la permitida| |X| |X|
|Cambiar la información de los metadatos de búsqueda|07. Gestionar diseño|Escenario positivo. Contenido con valores esperados| |X| |X|
|Cambiar la URL del home|07. Gestionar diseño|Escenario negativo. Se intenta ingresar un texto con saltos de línea| |X| |X|
|Cambiar el título de la metada del sitio|07. Gestionar diseño|Escenario negativo. Exceder la cantidad de caracteres recomendados, incluyendo saltos de línea| |X| |X|
|Cambiar el título de la metada del sitio|07. Gestionar diseño|Escenario negativo. Contenido incluye más información de la permitida| |X| |X|
|Cambiar la URL del home|07. Gestionar diseño|Escenario negativo. Se intenta ingresar un texto de gran extensión, que supere el tamaño| |X| |X|
|Convertir el sitio en privado|07. Gestionar diseño|Escenario negativo. El password ingresado es un correo electronico| |X| |X|
|Convertir el sitio en privado|07. Gestionar diseño|Escenario negativo. El password contiene más caracteres de los esperados, ademas de saltos de linea| |X| |X|
|Convertir el sitio en privado|07. Gestionar diseño|Escenario negativo. El password contiene más caracteres de los esperados| |X| |X|
|Convertir el sitio en privado|07. Gestionar diseño|Escenario positivo. El password es correcto| |X| |X|
|Convertir el sitio en privado|07. Gestionar diseño|Escenario negativo. El password es de solo espacios| |X| |X|
|Cambiar el idioma de publicación de los post|07. Gestionar diseño|Escenario negativo. El idioma de publicación recibe multiples caracteres, incluyendo saltos de linea| |X| |X|
|Cambiar el idioma de publicación de los post|07. Gestionar diseño|Escenario negativo. El idioma de publicación recibe más caracteres de los permitidos| |X| |X|
|Cambiar el idioma de publicación de los post|07. Gestionar diseño|Escenario positivo. Se configura el idioma con un valor valido| |X| |X|
|Cambiar el idioma de publicación de los post|07. Gestionar diseño|Escenario negativo. El idioma de publicación recibe solo espacios| |X| |X|
|Cambiar el título del sitio|07. Gestionar diseño|Escenario negativo. Contenido incluye saltos de línea| |X|X|X|
|Cambiar el título del sitio|07. Gestionar diseño|Escenario negativo. Contenido incluye más información de la permitida| |X|X|X|
|Cambiar el título del sitio|07. Gestionar diseño|Escenario positivo. El título del sitio se cambia a valores permitidos| |X|X|X|
|Cambiar el título del sitio|07. Gestionar diseño|Escenario negativo. El título del sitio ingresando solo espacios en el nombre| |X|X|X|
|Cambiar las redes sociales del sitio|07. Gestionar diseño|Escenario negativo. Ingresar un usuario de red social| |X| |X|
|Cambiar las redes sociales del sitio|07. Gestionar diseño|Escenario negativo. Ingresar redes sociales con saltos de línea| |X| |X|
|Cambiar las redes sociales del sitio|07. Gestionar diseño|Escenario negativo. Ingresar redes sociales con información de una mayor longitud que la permitida| |X| |X|
|Cambiar las redes sociales del sitio|07. Gestionar diseño|Escenario positivo. Se ingresa las redes sociales con el formato esperado| |X| |X|
|Cambiar las redes sociales del sitio|07. Gestionar diseño|Escenario negativo. Ingresar información de redes sociales con solo espacios| |X| |X|
|Cambiar las redes sociales del sitio|07. Gestionar diseño|Escenario negativo. Ingresar información de redes sociales con el protocolo https, mal conformado| |X| |X|
|Editar General Setting nombre y descripción|07. Gestionar diseño|Escenario positivo con nombre valido y  descripción valida| |X| |X|
|Editar General Setting nombre y descripción|07. Gestionar diseño|Escenario negativo con nombre valido y  descripción en null| |X| |X|
|Editar General Setting nombre y descripción|07. Gestionar diseño|Escenario negativo con nombre invalido y  descripción valida| |X| |X|
|Editar General Setting nombre y descripción|07. Gestionar diseño|Escenario negativo con nombre invalido y  descripción invalida| |X| |X|
|Editar General Setting nombre y descripción|07. Gestionar diseño|Escenario negativo nombre con valores numéricos | |X| |X|
|08. Editar_nombre_sitio|07. Gestionar diseño|Editar nombre sitio Positivo|X| | | |
|09. Editar_nombre_sitio_tamaño|07. Gestionar diseño|Editar nombre sitio Negativo|X| | | |
|10. Editar_zona_horario|07. Gestionar diseño|Editar zona horaria Positivo|X| | | |
|11. Editar_lenguaje_es|07. Gestionar diseño|Editar lenguaje Positivo|X| | | |
|11. Editar_lenguaje_en|07. Gestionar diseño|Editar lenguaje Positivo|X| | | |
