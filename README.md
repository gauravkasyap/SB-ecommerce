# SB-ecommerce

**A Spring Boot backend for managing the categories in an online store’s catalog.**

When a store reorganizes its catalog, a category’s name can change while its identity stays the same. SB-ecommerce gives each category a numeric ID and a display name. A catalog editor can use the REST API to create categories, list them, rename one by ID, or remove it.

This repository implements the **category API**. Product listings, carts, checkout, and a storefront UI are outside its current scope.

## How a store would use it

Imagine an online bookstore that sells textbooks and stationery. The editor wants to rename *Books* to *Textbooks* while keeping *Stationery* as it is.

| Category ID | Before the edit | After the edit |
| --- | --- | --- |
| 1 | Books | **Textbooks** |
| 2 | Stationery | Stationery |

The editor sends one request to change the first category.

```http
PUT /api/public/categories/1 HTTP/1.1
Host: localhost:8080
Content-Type: application/json

{"categoryName":"Textbooks"}
```

The **ID in the URL** selects the record. The **name in the JSON body** supplies the new label. Only the row for ID `1` changes.

If someone deletes the category before the editor submits the change, the API returns `404 Not Found`. The editor can refresh the list to see which categories still exist.

## How the backend handles the edit

The controller handles HTTP, the service decides whether the edit can proceed, and the repository reads and writes the data in H2.

```mermaid
sequenceDiagram
    participant Client as API client
    participant C as Controller
    participant S as Service
    participant R as JPA repository
    participant DB as H2
    Client->>C: PUT category 1 with name Textbooks
    C->>S: updateCategory(category, 1)
    S->>R: findById(1)
    R->>DB: Look up category 1
    DB-->>R: Matching row or no result
    R-->>S: Lookup result
    alt Category exists
        S->>S: Set the ID from the URL
        S->>R: save(category)
        R->>DB: Update the name
        R-->>S: Saved category
        S-->>C: Updated category
        C-->>Client: 200 OK
    else Category is missing
        S-->>C: ResponseStatusException
        C-->>Client: 404 Resource Not Found
    end
```

- [CategoryController](src/main/java/com/ecommerce/project/controller/CategoryController.java) reads the path and request body, calls the service, and turns the result into an HTTP response.
- The [CategoryService implementation](src/main/java/com/ecommerce/project/service/CategoryServic.java) checks that the ID exists before an update or deletion. For an update, it assigns the URL’s ID to the incoming category before saving it.
- [CategoryRepository](src/main/java/com/ecommerce/project/repositories/CategoryRepository.java) extends `JpaRepository<Category, Long>`. Spring Data JPA supplies the database operations, so the service can call `findAll`, `findById`, `save`, and `delete` without writing SQL.

### What happens when a name is invalid?

The [Category entity](src/main/java/com/ecommerce/project/model/Category.java) maps to the `categories` table. H2 generates the numeric `categoryId`. The `categoryName` field uses `@NotBlank` and `@Size(min = 5)`.

For example, if the bookstore submits `{"categoryName":"Pens"}`, the four-character name fails validation. On POST, Spring checks the request before calling the service. The [global exception handler](src/main/java/com/ecommerce/project/exception/MyGlobalExceptionHandler.java) returns `400 Bad Request` with the field that needs correction.

```json
{
  "categoryName": "category Name must contain 5 character"
}
```

The current controller applies `@Valid` only to POST. Clients should send a valid name on PUT as well, since the same field-level error response is not guaranteed for updates.

## Run locally

The [Maven build](pom.xml) uses **Java 21** and **Spring Boot 4.0.6** with Spring Web MVC, Spring Data JPA, Jakarta Validation, Lombok, and H2.

Install JDK 21 and Git, then clone the repository.

```sh
git clone https://github.com/gauravkasyap/SB-ecommerce.git
cd SB-ecommerce
```

Use the included Maven Wrapper from the project root.

| Platform | Start the API | Run the test |
| --- | --- | --- |
| Windows PowerShell | `.\mvnw.cmd spring-boot:run` | `.\mvnw.cmd test` |
| macOS / Linux | `sh mvnw spring-boot:run` | `sh mvnw test` |

Open the [category list](http://localhost:8080/api/public/categories) in a browser. A fresh database returns `[]`. H2 runs in memory, so **restarting the application clears all categories**.

## Try the bookstore example

Run the following commands in a second terminal using Bash, zsh, or Git Bash. Start with an empty database so the IDs match the example.

**Create the two categories and list them.** POST returns a confirmation message. GET shows the IDs that H2 assigned.

```sh
url=http://localhost:8080/api/public/categories

curl -sS -w '\n' -H 'Content-Type: application/json' \
  -d '{"categoryName":"Books"}' "$url"
curl -sS -w '\n' -H 'Content-Type: application/json' \
  -d '{"categoryName":"Stationery"}' "$url"
curl -sS -w '\n' "$url"
```

**Rename the first category and check both records.** Set `id` to the value returned for *Books*.

```sh
id=1
curl -sS -w '\n' -X PUT "$url/$id" \
  -H 'Content-Type: application/json' \
  -d '{"categoryName":"Textbooks"}'
curl -sS -w '\n' "$url"
```

Both IDs stay the same after the rename.

```json
[
  {"categoryId": 1, "categoryName": "Textbooks"},
  {"categoryId": 2, "categoryName": "Stationery"}
]
```

**Delete the first category and try to edit it again.** The final PUT returns `404`, and the list still contains *Stationery*.

```sh
curl -sS -w '\n' -X DELETE "$url/$id"
curl -sS -i -w '\n' -X PUT "$url/$id" \
  -H 'Content-Type: application/json' \
  -d '{"categoryName":"Books"}'
curl -sS -w '\n' "$url"
```

## API reference

All four operations return `200 OK` on success. POST and PUT accept a JSON body with a `categoryName` field.

| Method | Path | Operation | Successful response |
| --- | --- | --- | --- |
| GET | `/api/public/categories` | List categories | JSON array of IDs and names |
| POST | `/api/public/categories` | Create a category | `Category added Successfully` |
| PUT | `/api/public/categories/{categoryId}` | Rename a category | `Category with category id: 1` for ID 1 |
| DELETE | `/api/public/categories/{categoryId}` | Remove a category | `category with categoryId: 1 deleted successfully` for ID 1 |

For an unknown ID, PUT returns `404` with `Resource Not Found`, and DELETE returns `404` with `NOT Found`.

## Check the stored data

While the API is running, open the [H2 console](http://localhost:8080/h2-console). Use the [configured JDBC URL](src/main/resources/application.properties) `jdbc:h2:mem:test`, enter `sa` as the username, and leave the password blank. Run this query to compare the stored rows with the GET response.

```sql
SELECT * FROM categories;
```

### Test coverage

The [automated test](src/test/java/com/ecommerce/project/SB_ecommerce/SbEcommerceApplicationTests.java) checks that Spring can load the application context. The bookstore example above is a manual check of the four API operations and the missing-category response.
