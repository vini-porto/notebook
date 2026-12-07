---
tags: [csd214, test2, review, memorize]
---

# 99 – Memorize Sheet (read the day before)

> [!tip] Exam technique (learned from Test 1)
> 1. An option is right only if **every part** is true. Read to the end.
> 2. Wrong options = **believable mechanisms that don't exist** ("Spring/the browser/the compiler does it for you automatically").
> 3. Select-all: judge **each option alone**.
> 4. True/False with *always / never / every / final / automatically* is usually **False**.
> 5. For a code snippet, ask: **is this object managed or detached? Which transaction? Which layer decides?**

## The 12 rules that answer most questions
1. **Change it → save it.** In memory the change "sticks" (same object); with a DB it's lost.
2. **Repository = domain language.** Upsert `save`, `Optional` `findById`, `boolean` delete, **no storage types**, **no business rules**.
3. **Contract test = LSP made executable.** Callers are tested with a **fake**.
4. **`?` parameters, never `+`.** Injection turns data into code.
5. **try-with-resources closes; it doesn't roll back.** **Auto-commit is ON** by default.
6. **`getInt` turns NULL into 0** → use `getObject(col, Integer.class)` and wrapper types.
7. **`SQLException` → unchecked `RepositoryException(msg, e)`** (keep the cause).
8. **Managed objects save at commit; repository results are detached.** `merge` returns the managed **copy**.
9. **Entities: no-arg constructor, `@Id`, nothing final or sealed** (proxies are runtime subclasses).
10. **`@Transactional` on the SERVICE** = one all-or-nothing unit; repository calls **join** it.
11. **Flyway: add a new script, never edit an applied one** (checksum). No NOT NULL on shared columns.
12. **Security layers:** URL rules + `@PreAuthorize` + **scoped queries (404)**. Hiding a link ≠ protecting.

## Numbers and names
| Thing | Value |
|---|---|
| JDBC parameter / column index | starts at **1** |
| `ResultSet` cursor | starts **before** row 1 |
| `executeUpdate()` returns | number of rows affected |
| Redirect status | **302** |
| Not logged in | → `/login` (or 401) |
| Logged in, not allowed | **403** |
| Someone else's row (scoped query) | **404** |
| Migration name | `V2__add_x.sql`; sample: `V2_1__sample_x.sql` |
| Flyway history table | `flyway_schema_history` (with checksums) |
| Session table | `SPRING_SESSION` (`PRINCIPAL_NAME`) |
| Spring Boot / Security | 4 / 7 → `jakarta.`, `SecurityFilterChain`, `requestMatchers` |

## Pairs people mix up
| A | B |
|---|---|
| **JPA** = spec (`jakarta.persistence`) | **Hibernate** = provider (uses JDBC) |
| `persist` = always INSERT | `merge` = upsert, returns a managed copy |
| **EntityManagerFactory**: one per app, thread-safe | **EntityManager**: one per unit of work, not thread-safe |
| `validate` = check only | `update` = add only, never drop or change; `create` = wipe |
| `@DiscriminatorValue` = concrete classes only | `@Entity` = every class, abstract too |
| **owning side** = has the FK (the "many") | `mappedBy` = the other side |
| **Authentication** = who | **Authorization** = what |
| **Cookie** proves which browser | **CSRF token** proves our page |
| `HttpOnly` → protects against **XSS** cookie theft | `SameSite=Lax` → helps against **CSRF** |
| `th:text` escapes | `th:utext` = XSS |
| Session id → server can **revoke** | JWT → can't revoke until it expires |
| Fake (working shortcut) | Mock (records calls) / Stub (canned answers) / Spy (real + records) |
| Repository (a collection of domain objects) | Active Record (the object saves itself → 2 reasons to change) |

## Annotations → meaning
| Annotation | Meaning |
|---|---|
| `@Entity` / `@Table` / `@Id` / `@Column` | stored class / table / primary key / column |
| `@Inheritance(SINGLE_TABLE)` + `@DiscriminatorColumn` | one table + a type column |
| `@Transient` | not stored |
| `@Enumerated(EnumType.STRING)` | store the enum's name |
| `@Service` `@Controller` `@Configuration` `@Bean` | bean sources |
| `@GetMapping` / `@PostMapping` / `@RequestMapping` (class) | URL → method |
| `@PathVariable` / `@RequestParam` / `Principal` | path / form field / logged-in user |
| `@Valid` + `BindingResult` (right after) | validate the form |
| `@NotBlank` `@NotNull` `@PositiveOrZero` `@Size` `@Min` | validation rules |
| `@ExceptionHandler` | exception → page (in the controller) |
| `@ResponseStatus(NOT_FOUND)` | exception → 404 |
| `@Transactional` | all-or-nothing service method |
| `@PreAuthorize("…")` | method rule (403 on failure) |
| `@SpringBootTest` + `MockMvc`, `user(...)`, `csrf()`, `@WithMockUser` | security tests |

## "Why won't it start / why the error?"
| Symptom | Cause |
|---|---|
| `...$HibernateProxy is not a permitted subclass` | a sealed entity |
| `Unknown entity type` | not in `persistence.xml` / no `@Entity` |
| `Schema validation: missing column [x]` | wrong `@Column` name, a field without `@Column`, or no migration |
| a field comes back empty, with no error | its parent class has no `@Entity` |
| Flyway **checksum mismatch** | an applied migration was edited |
| `Can't configure requestMatchers after anyRequest` | URL rule order |
| a misspelled derived query | fails **at startup** |
| 403 on a form | no CSRF token (`action` instead of `th:action`) |
| "Too many connections" | resources not closed |
| `LazyInitializationException` | a lazy field touched after the EM closed |
