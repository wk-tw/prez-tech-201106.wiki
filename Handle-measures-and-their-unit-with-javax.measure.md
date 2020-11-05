## Dependances
```
implementation("javax.measure:unit-api:2.0")
implementation("tec.units:unit-ri:1.0.3")
```

## `Quantity`

```
data class User(
        val id: String,
        val firstName: String,
        val lastName: String,
        val dateOfBirth: LocalDate,
        val size: **Quantity<Length>**,
        val weight: **Quantity<Mass>**
)
```
