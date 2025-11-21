# Pokedex App

Una aplicación simple tipo **Pokedex** que muestra información de 15 Pokémon.

## 📌 Descripción del Proyecto

Esta Pokedex permite visualizar una lista de Pokémon con sus datos básicos como:

* Nombre
* Imagen
* Tipo(s)
* Peso
* Altura

Es un proyecto ideal para practicar consumo de APIs, manejo de listas y diseño de interfaces.

## 🚀 Características

* Lista de 15 Pokémon predefinidos.
* Vista detallada al seleccionar un Pokémon.
* Interfaz sencilla y responsive.
* Datos obtenidos de una API o de un archivo local (dependiendo de tu implementación).

## 🛠️ Tecnologías Utilizadas

* **React / Ionic / JavaScript** (dependiendo del stack que uses)
* HTML5
* CSS3

## 📂 Estructura del Proyecto

```
/project-root
│── src
│   ├── components
│   ├── pages
│   ├── data
│   │   └── pokemons.json
│   ├── assets
│   └── App.jsx
│── public
│── package.json
│── README.md
```

## 📄 Ejemplo de Formato de Pokémon

```json
{
  "id": 1,
  "nombre": "Bulbasaur",
  "tipo": ["Planta", "Veneno"],
  "altura": 0.7,
  "peso": 6.9,
  "imagen": "https://ruta-de-imagen.com/bulbasaur.png"
}
```

## ▶️ Cómo Ejecutar el Proyecto

1. Instala las dependencias:

```
npm install
```

2. Ejecuta el servidor de desarrollo:

```
npm start
```

3. Abre en tu navegador:

```
http://localhost:3000
```

## 🌟 Funcionalidades Futuras

* Buscador por nombre o tipo.
* Favoritos.
* Más Pokémon.
* Animaciones y mejor UI.

## 👨‍💻 Autor

Proyecto desarrollado por **Ragbert Francisco Polanco de Jesús**.

## 📜 Licencia

Este proyecto es de uso libre y educativo.
