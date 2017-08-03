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
  "categories" : {
    "arte" : {
      "name" : "Artes"
    }
  },
  "comments" : {
      "-KnEsfGIMnd7twAmM9Wk" : {
        "date" : 1498136360331,
        "response" : {
          "-KnFIXO1iSQacvY1oRjV" : {
            "date" : 1498143401760,
            "text" : "Cualquier cosa.",
            "user" : "HBTu2BXkzGRPqrjITKoMELsecCq2"
          }
        },
        "text" : "Que cosas?",
        "user" : "lCqKxqBTXwMKuv4KRYbImkLaC662"
      }
  },
  "credits" : {
    "qrKf42k8neeKcaFZSRjD5DWbxWE3" : {
      "-KqVrxAvv3uCPeS2NTUO" : {
        "date" : 1501642609606,
        "price" : 500,
        "type" : "Buy",
        "value" : 10
      }
    }
  },
  "publications" : {
    "-KlPbAlPgBw_3a7oVd9m" : {
      "category" : "default",
      "end" : 1598587328928,
      "gaucho" : "qrKf42k8neeKcaFZSRjD5DWbxWE3",
      "imageURL" : "https://68.media.tumblr.com/19f28ea147374e0468cf1bcf6d6ce5ad/tumblr_oco4vrOoFU1ve7p69o2_1280.jpg",
      "qulaify" : true,
      "state" : "Dj",
      "submissions" : 1,
      "text" : "Ramirez es un burrito que tenía de mascota en un campo en Tucumán. Quisiera reencontrarme con él pero no puedo moverme por un problema físico.\n Me gustaría que alguien lo traiga desde mi pueblo para poder saludarlo y luego volver a llevarlo.\n *la foto es del 2004, Ramirez puede haber cambiado un poco",
      "title" : "Reencontrarme con Ramirez",
      "user" : "lCqKxqBTXwMKuv4KRYbImkLaC662"
    }
  },
  "qualifications" : {
    "tDNLTI5LnjYHNc3EWgnyF0XVi093" : {
      "-KlUcMpjHTceeypkmTKr" : {
        "comment" : "prueba",
        "gaucho" : "lCqKxqBTXwMKuv4KRYbImkLaC662",
        "value" : 1
      }
    }
  },
  "reports" : {
    "-KqaZJCr_rCanHD-eaqC" : {
      "HBTu2BXkzGRPqrjITKoMELsecCq2" : {
        "date" : 1501740755459
      }
    }
  },
  "scores" : {
    "buen tipo" : {
      "lt" : 1
    }
  },
  "states" : {
    "HBTu2BXkzGRPqrjITK-eaqCCq2" : {
      "name" : "La Plata"
    },
  },
  "submissions" : {
    "-KqaZJCr_rCanHD-eaqC" : {
      "HBTu2BXkzGRPqrjITKoMELsecCq2" : {
        "date" : 1501740759171
      }
    }
  },
  "transferences" : {
    "Buy" : {
      "price" : 50,
      "value" : 1
    }
  },
  "users" : {
    "mPrmybfraneCagjOMB9fI1o15aj2" : {
      "admin" : true,
      "birthdate" : "9/4/1996",
      "city" : "1",
      "credits" : 0,
      "lastname" : "Pierobón",
      "name" : "Matías",
      "phone" : "+54 221 597-9482",
      "photoURL" : "https://firebasestorage.googleapis.com/v0/b/unagauchada-a8bae.appspot.com/o/users%2FmPrmybfraneCagjOMB9fI1o15aj2?alt=media&token=a2fe9fb6-fe15-4bf8-b1fb-4adba08e4c60",
      "qualification" : 17
    }
  },
  "⁠⁠⁠achievements" : {
    "buen tipo" : {
      "gt" : 11,
      "lt" : 100
    }
  }
}
```

