<a href="https://github.com/perracodex/kopapi">
    <img src="https://github.com/perracodex/kopapi/blob/main/.wiki/images/logo.png" width="256" alt="Kopapi">
</a>

**Kopapi** is library to generate OpenAPI documentation from [Ktor](https://ktor.io/) routes.

---

**Quick sample usage before diving into the Wiki:**

```kotlin
get("/items/{data_id}") {
  // Implement as usual
} api {
  tags = setOf("Items", "Data")
  summary = "Retrieve data items."
  description = "Fetches all items for a group."
  operationId = "getDataItems"
  pathParameter<Uuid>("data_id") { description = "The data set Id." }
  queryParameter<String>("item_id") { description = "Optional item Id to locate." }
  response<List<Item>>(status = HttpStatusCode.OK) { description = "Successful fetch." }
  response(status = HttpStatusCode.NotFound) { description = "Data not found." }
  bearerSecurity(name = "Authentication") { description = "Access to data." }
}
```

### Characteristics:

* Lightweight and minimally invasive integration.
* Provides `Swagger UI` and `ReDoc` out of the box for testing and documentation.
* Flexible and expressive `DSL` builder.
* No unnatural modifications to your routes. Just add the `api` documentation block after it.
* Support for arbitrary types, including `generics`, `collections` and complex nested structures.
* Support for [Kotlinx](https://github.com/Kotlin/kotlinx.serialization) and [Jackson](https://github.com/FasterXML/jackson-module-kotlin) annotations (under development).
* Generate schema outputs in `YAML` or `JSON` format.
* Well documented.

---

## Installation

Add the library to your project gradle dependencies.

```kotlin
dependencies {
  implementation("io.github.perracodex:kopapi:<VERSION>")
}
```

### Version Compatibility

| **Kopapi** | **Ktor**  | **Kotlin**      |
|------------|-----------|-----------------|
| 1.0.6      | \>= 3.0.0 | \>= 2.1.0       |     
| 1.0.5      | \>= 3.0.0 | 2.0.20 - 2.0.21 |

---

To see the library in action, check the [Kcrud](https://github.com/perracodex/kcrud) repository:

- https://github.com/perracodex/kcrud/blob/main/kcrud-core/src/main/kotlin/kcrud/core/plugins/ApiSchema.kt
- https://github.com/perracodex/kcrud/tree/main/kcrud-employee/src/main/kotlin/kcrud/domain/employee/api
- https://github.com/perracodex/kcrud/tree/main/kcrud-access/src/main/kotlin/kcrud/access/token/api/operate
- https://github.com/perracodex/kcrud/tree/main/kcrud-access/src/main/kotlin/kcrud/access/rbac/api
- https://github.com/perracodex/kcrud/tree/main/kcrud-core/src/main/kotlin/kcrud/core/scheduler/api

---

### License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.


