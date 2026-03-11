# ubiquitous-engine

 Vou fornecer um exemplo básico de uma API REST em Kotlin usando Ktor, incluindo a configuração de roteamento, a definição de um modelo de dados e como documentar os endpoints com OpenAPI. Além disso, incluirei exemplos de testes automatizados.

# 1. Configuração do Projeto
Aqui está uma estrutura inicial do seu projeto usando Gradle. Crie o arquivo `build.gradle.kts`:

```kotlin
plugins {
    kotlin("jvm") version "1.6.21"
    application
}

application {
    mainClass.set("io.ktor.server.netty.EngineMain")
}

repositories {
    mavenCentral()
}

dependencies {
    implementation("io.ktor:ktor-server-core:2.1.0")
    implementation("io.ktor:ktor-server-netty:2.1.0")
    implementation("io.ktor:ktor-serialization:2.1.0")
    implementation("io.ktor:ktor-server-openapi:2.1.0")
    implementation("io.ktor:ktor-server-swagger:2.1.0")
    testImplementation("io.ktor:ktor-server-tests:2.1.0")
    testImplementation("org.jetbrains.kotlin:kotlin-test:1.6.21")
}
```

# 2. Modelo de Dados
Crie uma classe de dados para representar um usuário:

```kotlin
data class User(val id: Int, val name: String, val email: String)
```

# 3. Configuração do Servidor
No arquivo `Application.kt`, configure o servidor e os endpoints:

```kotlin
import io.ktor.application.*
import io.ktor.http.*
import io.ktor.response.*
import io.ktor.routing.*
import io.ktor.serialization.*
import io.ktor.server.engine.*
import io.ktor.server.netty.*
import io.ktor.server.plugins.openapi.*
import io.ktor.server.plugins.swagger.*

fun main() {
    embeddedServer(Netty, port = 8080, module = Application::module).start(wait = true)
}

fun Application.module() {
    install(OpenAPI) {
        info {
            title = "User API"
            version = "1.0.0"
        }
    }
    
    install(Swagger) { url = "openapi.json" }
    
    routing {
        val users = mutableListOf<User>()

        get("/api/users/{id}") {
            val id = call.parameters["id"]?.toIntOrNull()
            val user = users.find { it.id == id }
            if (user != null) {
                call.respond(user)
            } else {
                call.respond(HttpStatusCode.NotFound)
            }
        }

        post("/api/users") {
            val user = call.receive<User>()
            users.add(user)
            call.respond(HttpStatusCode.Created, user)
        }
    }
}
```

# 4. Testes Automatizados
Adicione testes em um arquivo chamado `ApplicationTest.kt`:

```kotlin
import io.ktor.http.*
import io.ktor.server.testing.*
import kotlin.test.*

class ApplicationTest {
    @Test
    fun testGetUser() = withTestApplication({ module() }) {
        // Prepare data
        handleRequest(HttpMethod.Post, "/api/users") {
            addHeader(HttpHeaders.ContentType, ContentType.Application.Json.toString())
            setBody("""{"id":1,"name":"John Doe","email":"john@example.com"}""")
        }
        
        // Test get user
        val response = handleRequest(HttpMethod.Get, "/api/users/1").response
        assertEquals(HttpStatusCode.OK, response.status())
        assertEquals("""{"id":1,"name":"John Doe","email":"john@example.com"}""", response.content)
    }

    @Test
    fun testGetUserNotFound() = withTestApplication({ module() }) {
        // Test for a non-existing user
        val response = handleRequest(HttpMethod.Get, "/api/users/999").response
        assertEquals(HttpStatusCode.NotFound, response.status())
    }
}
```

# 5. Executando a Aplicação
- Para rodar a aplicação, use o comando:

```bash
./gradlew run
```

- Acesse a documentação Swagger em `http://localhost:8080/swagger-ui/`.

# Conclusão
Com esses códigos, você terá uma API REST básica com documentação OpenAPI e testes automatizados. Sinta-se à vontade para expandir e adicionar mais funcionalidades conforme necessário!
