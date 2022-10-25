Exercises are the core of Matt's Maths Problems. They contain maths problems, which is two thirds of the "Matt's Maths Problems" name. This page goes over what you need to know to start building your own exercises.

When you're building an exercise, keep in mind that I'm trying to make a big repository of exercises for everyone to use. If you make a good exercise send it to me, ideally with a pull request or issue in Github here.

# Overall concepts

There's three concepts you need to know before you start making exercises. They are:

- **Markdown**: This is used to format all your text and do stuff like make things bold.
- **Curly braces**: Also called "[Nunjucks](https://mozilla.github.io/nunjucks/)", curly braces will turn `{{a+b}}` into `4` (that is, if `a=3` and `b=1` of course).
- **Maths equations**: Writing maths equations when you only have a keyboard and no pen and paper is pretty hard. To get around this we use a language called "Latex".

Below we'll go through them in a bit more detail.

## Markdown

I haven't been able to put in Microsoft Word into the app. Microsoft won't let me and let's just say it'll make the app a bit heavy. So we're left with text but we still want to make things bold, include links and images, and make things look pretty. Luckily Markdown does just that.

Here's some of the ways to format things in Markdown:

`*One asterisk makes things italic*`: *One astrisk makes things italic*`

`**Two asterisks make things bold!**`: **Two astrisks make things bold!**

You can even put in a table like this:

```
| This is a heading | And the heading of the second column |
| ----------------- | ------------------------------------ |
| This is a row     | This is the second row second column |
```

| This is a heading | And the heading of the second column |
| ----------------- | ------------------------------------ |
| This is a row     | This is the second row second column |

[Click here for a Markdown cheat sheet](https://www.markdownguide.org/cheat-sheet/)

## Curly braces

MMP allows you to put together maths problems with random numbers, but how does it know what is the random number `a` and what is just a letter "a"? You need to surround it with two pairs of curly braces.

If you have a variable `a`, then to get that number out you do `{{a}}`. You can do a lot more inside those curly braces than just pulling out a random number though. You can do maths with them.

For example, if `x=5` and `y=2`, then `{{x+y}}` will give you `7`. `{{x*y}}` will give you `10`. `{{x**y}}` will give you `25`, because `**` means "to the power of" here.

In the background the system uses Nunjucks, which is extremely powerful. If you want to know more of the powers you now have, see the [Nunjucks templating docs](https://mozilla.github.io/nunjucks/templating.html#math). I've helpfully linked you to the most useful part of the docs, the Maths bit.

## Maths equations

We know that `**` means bold in Markdown, but there's another special character that we will really need - `$`. This one means "put a maths equation here".

Try it: $x+y$

Whoa do you see that? The $x$ and $y$ have come alive and are all fancy. That's cause here I used `$` to write `$x+y`.

That was easy. Now though how do you write $x \times y$?

That's a bit harder. You have to write `$x \times y$`. That's because there's an `x` button on your keyboard, and a `*` button which computer code uses, but no $\times$ button. So we have to write `\times`.

The `\times` bit comes from a language called Latex. It allows you to make pretty much any maths equation you like.

The academics among you will already be nodding your head, potentially having flashbacks about overdue papers. Latex, it turns out, is everywhere in academia. It's not as common in high schools though.

Let's try something more complex. Integrals. Here's one:

$\int_{b}^{a} x^2 dx$

That was: `$\int_{b}^{a} x^2 dx$`.

A key trick you might want is to use the double dollar sign for a full line of maths. This often has the effect of making the equation bigger, instead of cramming it into a single line. Let's try that integral again but instead use `$$` instead of `$`. It will also centre the equation.

```
$$
\int_{b}^{a} x^2 dx
$$
```

$$
\int_{b}^{a} x^2 dx
$$

Isn't that better?

If you have a maths equation you need printing, check out the [Wikibooks article on it](https://en.wikibooks.org/wiki/LaTeX/Mathematics#Symbols).

# The structure of an exercise

Let's build an exercise! You can load up exercises with information screens (written in Markdown) and problems. Finally, you can put in a finish screen if you want.

## Information screens

Maths is about learning and it's usually good to have a screen that tells the student how to complete the problems. To do this we have an information screen. The information screen is just text that is shown to the student. It is written in Markdown. This means you can put in all the stuff we looked at in the previous section. You can make things **bold** and put in maths equations.

You'll see that as you write in Markdown, the text will appear, fully formatted, in the example. This way you can see what it will end up looking like to a student!

You can add an information screen by pressing the "Add information screen" button.

## Finish message

This is a special kind of information screen that goes at the end. It is usually a "well done" kind of message, but you can put whatever you want. This could include motivational messages, links to further resources, your thoughts on the current economic state of the fishing industry, anything really.

Like information screens you can put in markdown here.

## Problems

Finally let's get to problems. Actually problems are the core of MMP so this kind of needs its own section. Let's do that!

# Building a problem

A problem can contain random variables, a problem statement, and an answer.

## Variables

MMP promises randomised problems. To do this we use what we call "variables" cause they can vary in value. Also, that's the computer term for just this thing.

- **Number**: This will choose a random number between what you set as min and what you set as max. Step is the distance between numbers. For instance, if `min=4`, `max=10`, and `step=2`, then the choices for the random number will be `4,6,8,10`.
- **Letter**: Sometimes you just need a random letter for algebra. This will give you one. Put the letters you don't want in `exclude`. To say you don't want another letter variable put it in curly brackets.

## Answers

Answers are almost always in curly brackets. For instance, if the answer is `a+b` then you'll put in `{{a+b}}` in the answer field. This will make it work out what `a+b` is for you and put that as the answer.

Currently you can have answers that are:

- Numbers
- Text
- Fillins

### Numbers

Maths is all about numbers, so the answers are often just numbers. Like 1. Or 2. In MMP, the answer will likely be a formula, so you're likely going to be putting in something like `{{a+b}}`.

There's a catch, though. Computers aren't very good with numbers, especially decimals. This is because they count in base 2. For instance, if the final answer is `0.3` then even if the student puts in `0.3` they won't get it right. That's cause you can't actually represent `0.3` in base 2! To make up for this we have Precision, which is how close the student needs to be, and Decimal Places, which is how many decimal places to show when printing out the answer.

### Text

The answer is text. Like this sentence. Or this one.

This answer type is a bit tricky. The problem is the student could put anything in there and we don't have the ability to check grammar, spelling, or ignore capitalisation yet. Most likely you're going to want to use multiple choice instead if the answer is text.

### Fillins

This is a bit harder. Sometimes you have a fancy maths equation and you want the student to fill in the missing numbers. For instance, you might have a matrix, or you might be asking for the result of an exponent. To allow this we have the **Fillins** answer type.

A fillin question might look something like this:

![image](https://user-images.githubusercontent.com/113327250/197679078-e7d72c7d-35a4-4a48-a65f-de531ddf39fe.png)

The student can then enter the numbers directly into the equation.

To allow fillins there's a new function called `fillin(answer)` that is accessible only when entering in fillin answers. You write `fillin(answer)` where you had the answer.

For example, the above was done with the following code:

```
$$
\frac{ {{b}} }{ {{a}} }={{fillin(floor(b/a))}}\frac{ {{fillin((b%a))}} }{ {{a}} }
$$
```

Here's where I've got to admit something. Fillins are a hack. I've been using Katex in ways it was never intended to be used and quite frankly I worry about the reaction of the Katex developers when they hear I've been using it this way. But it works...mostly. You should always try and test fillins to make sure they display what you're expecting. Sometimes they can also have some weird thing where the field is hard to click.

If the fillin is too small, you usually need to have a separate line for the maths. I.e. instead of going `$\frac{a}{b}$` use the double dollar sign like this:

```
$$
\frac{a}{b}
$$
```

## Optional extras

At the top right of each problem there are three lines that open a menu. From here you can toggle some optioanal extras that might help you make better problems and exercises. They take up a bit more space though so we don't include it right off the bat.

### Parameters

Let's say you've got an adding problem. You say "`a` and `b` are numbers between 1 and 10, what's `a+b`?"

Great! You can generate lots of problems with this one problem spec. Up to 100 unique problems in fact (or 50 if you're extremely pedantic and decide that `4+8` is the same as `8+4`).

You decide, though, that you want to get the problem to be a bit harder. Maybe adding two numbers between 1 and 15. Then a bit harder again with numbers between 10 and 20.

"That's a bit annoying," you think, "I have to rewrite the entire problem again!"

This is the situation parameters are supposed to help. You can set parameters to be a number, say `min_parameter = 1` and `max_parameter = 10`. Then when you repeat the problem it will ask you for what you want to set the parameters to.

When you're doing the variables, you can then set `min = {{min_parameter}}` and `max = {{max_parameter}}`. That way the two numbers you're adding will be between whatever is set for `min_parameter` and whatever is set for `max_parameter`.

# Functions you can use in curly braces

The simple arithmetic of adding, subtracting, multiplying, dividing, and exponents gets you a lot of places, but maths has a lot more than that. Unless you want to manually work out `cos` every time you might need some functions.

Actually, first there are a few constants that you might want and they're represented this way:

- **pi**
- **e**

And then there are some functions you can refer to. Here are the rounding and integer functions:

- `round(number)`: Round the number to the nearest integer
- `floor(number)`: The integer below the number
- `ceil(number)`: Round up to the integer above
- `abs(number)`: The absolute value of the integer, i.e. if it's negative turn it positive
- `max(a,b,c...)`: The maximum number of a bunch of numbers
- `min(a,b,c...)`: The minimum number of a bunch of numbers
- `lcm(a,b)`: The lowest common multiple of two numbers
- `gcd(a,b)`: The greatest common divisor of two numbers
- `random()`: A random number

You can also have trig functions:

- `sin(number)`
- `cos(number)`
- `tan(number)`
- `asin(number)`: arcsin, or the inverse of the `sin` function
- `acos(number)`: arccos, or the inverse of the `cos` function
- `atan(number)`: arctan, or the inverse of the `tan` function

Exponent functions are below:

- `ln(number)`: The natural logorithm

Here are some helpful additional functions:

- `showDecimals(number, decimalplaces)`: Show a number to a set number of decimal places. This is specific, so for `showDecimals(81,2)` it will show $81.00$. Useful for rounding.
- `pip(number)`: This returns a plus if the number is positive. OK, so, you know how there are negative numbers? Well adding a negative number is the same as subtracting it, but if you just type in `{{a}} + {{b}}` and `b` is negative it'll look like $2+-3$ when you actually want $2-3$. So instead you write `{{a}} {{pip(b)}} {{b}}`.

# Tips, tricks, and additional considerations

## Curly braces in maths equations

Maths equations like $\frac{a}{b}$ are expressed as `$\frac{a}{b}$`. That's great and all, but see how Latex used curly braces as well? That can sometimes get us into trouble. Let's say you want to have `a` and `b` as variables, you might just want to go `$\frac{{{a}}}{{{b}}}$`. That won't work, because the first two curly braces will be counted as the start of a variable!

There are two ways of getting around this:

- **Use spaces**: Most of the time Latex removes spaces in maths equations, so you can write `$\frac{ {{a}} }{ {{b}} }$` and that'll work great!
- **Put the curly braces in the variable**: If the above doesn't work, the second trick is to have the variable return the curly braces as well. In the above it will be `$\frac{{'{' + a + '}'}}{{'{' + b + '}'}}$`. Once it's done parsing all that, it'll return `$\frac{a}{b}$`.

## Going from the answer to the question

Let's say you had a problem like "What is a/b?", wanting the answer to be an integer. Now you might approach creating this problem by having two variables, `a` and `b`. You then write the following in the question:

```
What is {{a}} / {{b}}?
```

and have this for the answer:

```
{{a/b}}
```

But of course most of the time you'd get a decimal here. The big brained among you might go "Let's do min as `{{2*a}}` and step as `{{a}}` then `b` will always divide `a`! That's true, but it's far easier to go from the answer to the question for this one. Make two variables `a` and `b`, make the question `What is {{a*b}} / {{b}}?`, then the answer will be just `{{a}}`!

There's many cases where having one of the variables be the answer makes the question a lot easier to write. It's always something to keep in your back pocket!