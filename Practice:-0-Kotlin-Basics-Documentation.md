### Objective

You are to create a Kotlin application that makes use of different variables and expressions to output different sets of data.

### Requirements

- *The application must create a variable for pounds (lbs) and convert it to kilograms (kg) then output the initial value and converted value.*
- *The application must create a variable for miles (mi) and convert it to kilometers (km) and then output the initial value and converted value.*
- *The application must create a variable for Fahrenheit (°F) and convert it to Celsius (°C) and then output the initial value and converted value.*
- *The application must calculate the average age of a group of 10 students then display the ages of all the students and the average age of the students.*
- *The application must output a multiline/regular string. The multiline/regular string will be a fantasy story based on what you will come up with, either based on an existing story or your own creation. The story must include 5 character names, equipment names, item names, or ability names that were assigned to different variables and concatenated to the output.*

### Sample Output

![image](https://github.com/user-attachments/assets/4ef5e0a6-1709-40d8-97a0-c2a20746e614)


---

### Conversion

the computer needs to know what to convert, so Kotlin has to ask us first, before conversion. Instruction did not state,  “enter a number for conversion”.  The sample Output seems to have displayed the conversion automatically, in this case we may use random generation.

### But before that, what is the process of conversion?

![image](https://github.com/user-attachments/assets/d27d1a2c-6299-44a5-ba28-13075c78271e)

now we make this calculation in Kotlin.

### In Kotlin

first, we need an entry point of our program.

```kotlin
fun main() {
	#our code
}
```

before we computerize the conversion. though not necessarily (and mostly in my preference in this build), is that we have to random generate a number each time the code runs or reruns. and for that we import a library.

```kotlin
import kotlin.random.Random
```

## Part 1

### Pounds in kilogram

we know that in formula:

```kotlin
kg = lbs * 453592 / 1000000
```

multiplying by 453592 (to convert pounds to milligrams) and then dividing by 1000000 (to convert from milligrams to kilograms) allows us to perform the conversion using integer arithmetic.

- what’s an integer arithmetic?
    - refers to mathematical operations (addition, subtraction, multiplication, and division) that are performed using integers, which are whole numbers (positive, negative, or zero) without any decimal or fractional part.

now, we create a random number.

```kotlin
val pounds = Random.nextInt(1, 300)  // Random weight between 1 and 300 pounds
```

why `val`? not `var`?

- we know that:
    - `var` is mutable, meaning the value changeable.
    - `val` is immutable, meaning the value is not changeable.
    
    in our case, we choose `val` not `var` . because the values from the variables are needed for the conversion. Using `val` here signifies that once the value of kilograms is calculated, it won't change throughout that particular scope. You’re only interested in the final result, and you don’t need to modify it after its initial calculation.
    

`next.Int()` 

- is a property from the `Random` library that we imported, and the parameters: `(1, 300)` is to run within those numbers. essentially, we created a random number Integer that generated from 1 - 300.

```kotlin
println("Weight in Pounds: $pounds (lbs)")
```

this is to display the original value before conversion.

```kotlin
 val kilograms = pounds * 453592 / 1000000
```

and now, this part is the conversion part. the random generated integer is in the `pounds` in which be calculated with the formula for converting pounds to kilograms.

```kotlin
kg = lbs *  453592 / 1000000
```

so, it will be assigned to the variable kilograms as a result. it will then printed out with `println` to show the value converted from `pounds` to `kilograms` .

```kotlin
println("Converted in Kilograms: $kilograms (kg)")
```

reiterate the process for  `kilograms` and `celsius`

now since, this is the part 1 of the code, let’s put it to a different function, let’s name it `conversion`:

```kotlin
fun main() {
  #currently empty
}
fun conversion() {
    // random pounds and convert to kilograms
    val pounds = Random.nextInt(1, 300)  // Random weight between 1 and 300 pounds
    println("Weight in Pounds: $pounds (lbs)")
    val kilograms = pounds * 453592 / 1000000
    println("Converted in Kilograms: $kilograms (kg)")
    println("==================================")

    // random miles and convert to kilometers
    val miles = Random.nextInt(1, 500)
    println("Length in Miles: $miles (mi)")
    val kilometers = miles * 160934 / 100000
    println("Converted in Kilometers = $kilometers kilometers (km)")
    println("==================================")

    // random Fahrenheit and convert to Celsius
    val fahrenheit = Random.nextInt(-50, 120)
    println("Temperature from Fahrenheit: $fahrenheit (°F)")
    val celsius = (fahrenheit - 32) * 5 / 9
    println("Converted in Celsius = $celsius (°C)")
    println("==================================")
}
```

we then invoke the `conversion` function to the `main` function.

```kotlin
fun main() {
    conversion()
}
fun conversion() {
    // random pounds and convert to kilograms
    val pounds = Random.nextInt(1, 300)  // Random weight between 1 and 300 pounds
    println("Weight in Pounds: $pounds (lbs)")
    val kilograms = pounds * 453592 / 1000000
    println("Converted in Kilograms: $kilograms (kg)")
    println("==================================")

    // random miles and convert to kilometers
    val miles = Random.nextInt(1, 500)
    println("Length in Miles: $miles (mi)")
    val kilometers = miles * 160934 / 100000
    println("Converted in Kilometers = $kilometers kilometers (km)")
    println("==================================")

    // random Fahrenheit and convert to Celsius
    val fahrenheit = Random.nextInt(-50, 120)
    println("Temperature from Fahrenheit: $fahrenheit (°F)")
    val celsius = (fahrenheit - 32) * 5 / 9
    println("Converted in Celsius = $celsius (°C)")
    println("==================================")
}
```

yes, we will do the same with the remaining parts. not necessary, but i believe, by separating each tasks is a good practice for good clean codes.

---

## Part 2

<aside>
📢

- *The application must calculate the average age of a group of 10 students then display the ages of all the students and the average age of the students.*
</aside>

### Getting the Average

with this, it means we would have to sum up all the ages of the students. then divide it with the number of the students. now we get the average. 

I was thinking of explicit setting the ages for each students, but i would like a little difficulty by utilizing our random library that is imported.

so this means, the ages of each 10 students will be randomly generated, rather than explicitly saying the ages like this:

```kotlin
 val ages = listOf(18, 20, 19, 22, 21, 23, 20, 19, 22, 21)
```

### Getting the average age of 10 students.

1 ) first, we need a function to be called in the entry point of our program, just like `conversion` function.

```kotlin
package com.example.practiceactivity0_kotlinbasics

import kotlin.random.Random

fun main() {
    conversion()
    averageAgeStudents()
}
fun conversion() {
 //  . . .
}

fun averageAgeStudents() {
 // currently empty
}
```

2 ) setting the random ages of 10 students

```kotlin
val ages: List<Int> = List(10) {Random.nextInt(18,28) }
```

a variable `ages` with a keyword `val` because in order to get the average, we need to use the original value from `ages` with the use of `val` .

we specified it that the  type of the variable will be a list:

```kotlin
List<Int>
```

and then assigned it to the result of:

```kotlin
List(10) {Random.nextInt(18,28) }
```

`List(10)`

- this means the list will have 10 elements , and with the use of `{ }` .
- we generate an Integer from 18 - 28, filling out those ages of students.

```kotlin
{Random.nextInt(18,28) }
```

we then print out the ages of the students:

```kotlin
 println("ages $ages")
```

then get the average of the ages:

```kotlin
val age_average = ages.average()
```

`age.average()`

- we accessed the list then used a built in function `average()` to get the average.

then we print out the average:

```kotlin
println("average age: $age_average")
```

### output:

```kotlin
==================================
Length in Miles: 395 (mi)
Converted in Kilometers = 635 kilometers (km)
==================================
Temperature from Fahrenheit: -7 (°F)
Converted in Celsius = -21 (°C)
==================================
ages [18, 27, 22, 20, 24, 21, 24, 27, 18, 22]
average age: 22.3
```

The problem however is that, it is not displaying the ages separately like the example:

![image](https://github.com/user-attachments/assets/be138141-5da2-4d20-a41c-637dfbe5df98)

we can do that by  using `forEach`. 

```kotlin
ages.forEachIndexed { index, age ->
    println("Age of student ${index + 1}: $age")
}
```

meaning, we have to access the `List` first, then interpolate `foreach`. but what does a `forEach`  do? it is an `array` method, that is used to perform calculations on each `elements` inside thar `array` . well in our case, it’s `List` . the syntax is:

```kotlin
collection.forEach { element -> /* operation */ }
```

so in our case:

```kotlin
ages.forEachIndexed { index, age ->
    println("Age of student ${index + 1}: $age")
}
```

it accessed the `ages` , which is a `List` . in this case, we can use array properties such as `forEach`:

```kotlin
ages.forEachIndexed {element -> /* operation */}
```

now we move on to the element, in our case, we have to access the `index` and the `age` value themselves.

```kotlin
ages.forEachIndexed { index, age -> }
```

therefore, `index` and `age` will be our parameter. but, what is that arrow?

```kotlin
ages.forEachIndexed { index, age -> }

//example
// val lambdaName = { parameter1: Type1, parameter2: Type2 -> 
    // Body of the lambda
//}
```

- **Parameters:** `parameter1`, `parameter2` are inputs to the lambda.
- **Arrow (`>`):** Separates parameters from the lambda body.
- **Body:** Contains the operations or logic that the lambda performs. If it’s a single expression, the result of that expression is returned implicitly.

basically, `->` automatically returns the calculation within the `{ }` . then the calculation is:

```kotlin
    println("Age of student ${index + 1}: $age")
```

it returns, this line of code. in which

`index` : it access the current `index` value and adding by `1` whilst also printing put the `age` value.

### output:

![image](https://github.com/user-attachments/assets/edcb0b2d-4f16-4753-9796-c5cde3274185))

## Part 3

<aside>
📢

The application must output a multiline/regular string. The multiline/regular string will be a fantasy story based on what you will come up with, either based on an existing story or your own creation. The story must include 5 character names, equipment names, item names, or ability names that were assigned to different variables and concatenated to the output.

</aside>

in this part, we need

- 5 each of
    - character names
    - equipment names
    - item names
    - ability names

each of these will be assigned to a `variable` .

- a story
    - in which we use `multi line` string, `"""` . and concatenate those declared variables.
- then we `print`.

1 ) we need to create a new separate function for this part, just like `converstion` and `averageAgeStudents` . let’s name it `goofyFantasyStory` .

```kotlin
package com.example.practiceactivity0_kotlinbasics

import kotlin.random.Random

fun main() {
    conversion()
    averageAgeStudents()
    goofyFantasyStory()
}
fun conversion() {
 // . . .
}
fun averageAgeStudents() {
	// . . . 
}
fun goofyFantasyStory() {
 // currently empty
}

```

2 ) making the variables

```kotlin
    val hero = "Aragorn"
    val weapon = "Andúril"
    val ally = "Gandalf"
    val foe = "Sauron"
    val quest = "Destroy the One Ring"
```

we used `val` because we only need to interpolate it.

3 ) the story

```kotlin
  val story = """
        In a land of great danger and mystery, a brave hero named $hero set out on a perilous journey.
        Armed with the legendary sword $weapon, $hero was joined by the wise and powerful wizard $ally.
        Their quest was to thwart the evil plans of the dark lord $foe and $quest.
        Along the way, they faced numerous challenges and made unexpected allies.
        Together, they forged a path through darkness and hope to bring peace to the world.
    """.trimIndent()
```

`trimIndent()`

- to ensure that your multiline string has no extra leading spaces and aligns neatly in your output, reflecting the intended formatting.
- if we don’t use `trimIndent()`, of course there will be unexpected spaces:

### Done! final output:

![image](https://github.com/user-attachments/assets/4e7b44d6-1341-463a-b32f-6d3335e0d7a3)