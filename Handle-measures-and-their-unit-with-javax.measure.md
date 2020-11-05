## Dependence
```
implementation("javax.measure:unit-api:2.0")
implementation("tec.units:unit-ri:1.0.3")
```

## `javax.measure.Quantity`

### Definition

```
public interface Quantity<Q extends Quantity<Q>>
```

> Note: Recursion

Example:
```
data class User(
    val id: String,
    val firstName: String,
    val lastName: String,
    val dateOfBirth: LocalDate,
    val size: Quantity<Length>,
    val weight: Quantity<Mass>
)
```

### Unit

Units from `tec.units.ri.unit.Units`
```
public static final Unit<Power> WATT = addUnit(new AlternateUnit<Power>(JOULE.divide(SECOND), "W"), Power.class);
```
```
public interface Unit<Q extends Quantity<Q>>
```
```
public interface Power extends Quantity<Power>
```

### Create Instance

Use method `getQuantity`
```
public static <Q extends Quantity<Q>> Quantity<Q> getQuantity(Number value, Unit<Q> unit)
```

Example:
```
val weight = Quantities.getQuantity(300, Units.KILOGRAM)
```

### Serialization & Deserialization

#### Does not implement Serializable

```
@Test
fun serialize() {
    Quantities.getQuantity(300, Units.KILOGRAM)
        .let(jacksonObjectMapper()::writeValueAsString)
        .also(System.out::println)
}
```
```
com.fasterxml.jackson.databind.JsonMappingException: Infinite recursion (StackOverflowError) ...
```

#### Must implement custom Jackson serializer and deserializer

```
@Test
fun serialize() {
    Quantities.getQuantity(300, Units.KILOGRAM)
        .let(mapper::writeValueAsString)
        .also(System.out::println)
}
```
```
{"value":300.0,"unit":"kg"}
```

### Create custom unit

Create new unit
```
val HORSE_POWER = Units.WATT.multiply(756.7)
```

Add it into SimpleUnitFormat for parsing
```
SimpleUnitFormat.getInstance().label(HORSE_POWER, "hp")
```

Example:
```
@Test
fun customUnit() {
    Quantities.getQuantity(300, CustomUnits.HORSE_POWER)
        .let(mapper::writeValueAsString)
        .also(System.out::println)
}
```
```
{"value":300.0,"unit":"hp"}
```
```
@Test
fun customUnit() {
    Quantities.getQuantity(300, CustomUnits.HORSE_POWER)
        .toString()
        .also(System.out::println)
}
```
```
300 hp
```

### Conversion
```
@Test
fun convertUnit() {
    Quantities.getQuantity(100, CustomUnits.HORSE_POWER)
        .to(Units.WATT)
        .let(mapper::writeValueAsString)
        .also(System.out::println)
}
```
```
{"value":75670.0,"unit":"W"}
```