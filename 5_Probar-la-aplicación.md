# ✅ Probar la Aplicación

Esta sección explica cómo podés verificar el correcto funcionamiento de la aplicación una vez levantados los servicios.

---

## 🔎 Documentación Swagger

Cada microservicio cuenta con su propia documentación Swagger para inspeccionar y probar las APIs de forma interactiva:

- 🧑 **User Service** → [http://localhost:8080/swagger/index.html](http://localhost:8080/swagger/index.html#)
- 🐦 **Tweet Service** → [http://localhost:8081/swagger/index.html](http://localhost:8081/swagger/index.html#)
- 📰 **Timeline Service** → [http://localhost:8082/swagger/index.html](http://localhost:8082/swagger/index.html#)

Desde allí podés explorar los endpoints y realizar pruebas sin necesidad de herramientas externas.

---

## 💻 Colecciones REST

En la carpeta del proyecto llamada `rest-collections` se incluyen archivos de colección para [Insomnia](https://insomnia.rest/) que permiten probar los flujos completos de la aplicación.

> Podés importar estas colecciones en Insomnia y modificar los datos según tus pruebas.

---

## 🧪 Paso a paso sugerido para probar el flujo básico

1. **Crear dos usuarios**  
   - Uno con rol de *follower*, otro como *following*.

2. **Generar una relación de seguimiento**  
   - Hacer que el usuario *follower* siga al usuario *following* mediante el endpoint `/follow`.

3. **Publicar un tweet**  
   - Usar el usuario *following* para crear un tweet a través del endpoint del Tweet Service.

4. **Consultar el timeline del follower**  
   - Usar el usuario *follower* para obtener su timeline desde el Timeline Service.

✅ El tweet creado por el *following* debería aparecer en el timeline del *follower*.

---

## 🔁 Pruebas extendidas sugeridas

- Repetir el flujo con múltiples usuarios.
- Probar relaciones de muchos-a-muchos (un usuario siguiendo a varios y varios siguiendo a uno).
- Crear múltiples tweets desde distintos usuarios seguidos y verificar el orden y consistencia del timeline.

> Ejemplo: Crear 10 usuarios, cada uno con 3 follows, publicar 2 tweets por usuario seguido, y validar que el timeline se construya correctamente con los últimos tweets ordenados por fecha.

---
