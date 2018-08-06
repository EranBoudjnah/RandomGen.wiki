_RandomGen_ comes with some Data Providers baked in. Below is a comprehensive list.

## Data Providers

**`.returning(ENUM_VALUE)`**

Returns a valid enum value at random. `ENUM_VALUE` can be any of the values of the desired enum to be used. The actual value chosen does not matter and will not affect the returned values.

### Example
```java

RandomGen<ObjectClass> randomGen = new RandomGen.Builder(RandomGen.InstanceProvider { ObjectClass() })
	.withField("type")
	.returning(EnumType.ENUM_VALUE_1)
	.build();
```

Usage:
```
> randomGen.generate();
ObjectClass { type: EnumType.ENUM_VALUE_1 }

> randomGen.generate();
ObjectClass { type: EnumType.ENUM_VALUE_3 }

> randomGen.generate();
ObjectClass { type: EnumType.ENUM_VALUE_2 }
```

***

**`.returning(List<ANY_VALUE>)`**

Returns a random value out of the provided list. `ANY_VALUE` can be a value of any type.

### Example
```java

RandomGen<ObjectClass> randomGen = new RandomGen.Builder(RandomGen.InstanceProvider { ObjectClass() })
	.withField("location")
	.returning(Arrays.asList("Home", "Away", "Unknown"))
	.build();
```

Usage:
```
> randomGen.generate();
ObjectClass { location: "Unknown" }

> randomGen.generate();
ObjectClass { location: "Home" }

> randomGen.generate();
ObjectClass { location: "Away" }
```

***

**`.returning(DATA_PROVIDER)`**

***

```
returning(DATA_PROVIDER, INSTANCES_COUNT)
```

***

```
returning(DATA_PROVIDER, MIN_INSTANCES_COUNT, MAX_INSTANCES_COUNT)
```

***

```
returningBoolean()
```

***

```
returningByte()
```

***

```
returningByte()
```

***

```
returningBytes(SIZE)
```

***

```
returningBytes(MIN_SIZE, MAX_SIZE)
```

***

```
returningDouble()
```

***

```
returningExplicitly(ANY_VALUE)
```

Returns the same value every time. `ANY_VALUE` can be a value of any type.

***

```
returningFloat()
```

***

```
returningInteger()
```

***

```
returningLong()
```

***

```
returning(MIN_DOUBLE, MAX_DOUBLE)
```

***

```
returning(MIN_FLOAT, MAX_FLOAT)
```

***

```
returning(MIN_INT, MAX_INT)
```

***

```
returning(MIN_LONG, MAX_LONG)
```

***

```
returningSequentialInteger()
```

***

```
returningUuid()
```

***

```
returningRGB(WITH_ALPHA)
```

***

```
returningLoremIpsum()
```

***

```
returningLoremIpsum(LENGTH)
```

***

```
returningLoremIpsum(MIN_LENGTH, MAX_LENGTH)
```

***

```
returningLoremIpsum(MIN_LENGTH, MAX_LENGTH, PARAGRAPH_DELIMITER)
```

