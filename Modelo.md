Esquema de la base de datos:

### RootRef : Object

Property | Type | Required | Description
--------: | ---- | -------- | :-----------
`config` | `Config` | ✔ | Configuraición de datos variantes.
`users` | `[User]` | ✔ | El nodo que contiene a los usuarios.
`publications` | `[Publication]` | ✔ | El nodo que contiene a los favores.
`submissions` | `[Submission]` | ✔ | Para cada favor, quienes estan postulados.
`qualifications` | `Qualification` | ✔ | Comentarios que hace un solicitante cuando terminan su gauchada.
`credits` | `[Credit]` | ✔ | Los movimientos sobre los creditos de los Usuarios.
`categories` | `[Category]` | ✔ | Las categorias que un usuario puede tener, dado sus creditos.
`comments` | `[Comment]` | ✔ | 
`transferences` | `[Transference]` | ✔ | 
`reports` | `[Report]` | ✔ | 
`scores` | `[Score]` | ✔ | 
`states` | `[State]` | ✔ | 
`⁠⁠⁠achievements`| `⁠⁠⁠[Achievements` | ✔ | 

### User : Object

Property | Type | Required | Description
-------- | ---- | -------- | -----------
`nombre` | String | ✔ | 
`apellido` | String | ✔ | 
`fechaNacimiento` | String | ✔ | 
`ciudad` | String | ✔ | 

### Publication : Object

Property | Type | Required | Description
-------- | ---- | -------- | -----------
`user` | String | ✔ | id del usuario que solicita
`texto` | String | ✔ |  texto del favor
`gaucho` | String | | id postulante seleccionado
`photo` | URL | | imagen del favor

### Postulantes : Object

Property | Type | Required | Description
-------- | ---- | -------- | -----------
`id : String` | Postulante | ✔ | Postulantes para el favor de id `id`

### Submission : Object

Property | Type | Required | Description
-------- | ---- | -------- | -----------
`id : String` | Boolean | ✔ | Si el usuario de id `id` es postulante

### Qualification : Object

Property | Type | Required | Description
-------- | ---- | -------- | -----------
`texto` | String | ✔ | Comentario dela calificacion
`puntos` | Number| ✔ | puntos de calificacion

### Credit : Object

Property | Type | Required | Description
-------- | ---- | -------- | -----------
`tipo` | String (enumerated) | ✔ | Uno de los tipos de movimiento
`cantidad` | Number| ✔ | cantida de creditos movidos
`fecha` | Date | ✔ | fecha del movimiento

### Category : Object

Property | Type | Required | Description
-------- | ---- | -------- | -----------
`gt` | Number | | Cantidad de puntos mayor al valor `gt`
`lt` | Number | | Cantidad de puntos menor al valor `lt`
`eq` | Number | | Cantidad de puntos iguales

### Ejemplo

```json
{
    "config": {
        "procioCredito" : 50
    },
    "users": {
        "Ui123dF" : {
            "nombre": "Matías",
            "apellido" : "Pierobon"
        }
    },
    "submissions": {}
}
```

