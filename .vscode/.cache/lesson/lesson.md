# Lesson: 58: Discount Calculator

Cheat concern: medium

## Estimated time

~40 minutes

## Goal

Write a C# program that uses constants and a switch to work out a member discount.

## Concepts

const, switch with strings, ToLower(), working with percentages, and the C currency format.

## Instructions (step by step)

Lesson: Discount Calculator. The student writes a C# program that uses constants and a switch to work out a member discount.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Constants. New idea: a const is a value with a name that can never change. Show the sales tax example. The student creates one for each level. Basic is 0.05 in the assignment, and the example shows 0.10. The student picks a higher one for gold, unless the teacher gave a number. The price of the item is a constant too.
3. Ask for the level. The student reads it and makes it lowercase. A yellow warning about a possible null value after Console.ReadLine is fine for now.
4. Switch. Recap switch from assignment 55. Each case stores the matching discount in a variable. Ask what an unknown level should get, and use default for it.
5. Work it out. The discount in dollars is the price times the rate, and the final price is what is left. Both are shown as money. Recap :C from assignment 46.
6. Test it. Have the student try all three levels and an unknown one, and check one by hand. Double is fine here because the assignment uses it. If decimal is used, the numbers need an m at the end.
7. Explain it. Ask the student, in their own words, why the rates are constants, and how the final price is worked out.

Common mistakes: typing the numbers again in the switch and not using the constants, trying to change a const, showing the rate and not the dollars, working out the price in every case, a variable without a value when no case matches.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Critical Thinking**: Check a discount by hand and explain how the program gets from a percentage to a price. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Create the constants**
   Student must show: Each discount rate and the price of the item is a constant with a clear name.
3. **Choose the discount**
   Student must show: A switch picks the rate for basic, silver or gold, and capital letters do not matter.
4. **Work out the price**
   Student must show: The discount in dollars and the final price are calculated from the constants and shown as money.
5. **Test every level**
   Student must show: The student ran all three levels and an unknown one, and checked one result by hand.
6. **Explain it**
   Student must show: The student explains in their own words why the rates are constants, and how the final price is worked out.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 6 done · about 35 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 25 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 20 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 15 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 5 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### A value that never changes

```csharp
const double SalesTax = 0.07;
double lamp = 40;
Console.WriteLine($"Tax: {lamp * SalesTax:C}");
```

### Storing a result in each case

```csharp
string size = "large";
int shots;
switch (size)
{
    case "large": shots = 3; break;
    default: shots = 1; break;
}
Console.WriteLine(shots);
```

### Percent of a number

```csharp
double students = 250;
double absent = students * 0.04;
Console.WriteLine(absent);
Console.WriteLine(students - absent);
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
