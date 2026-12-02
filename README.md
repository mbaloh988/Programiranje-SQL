<!--
author:   Your Name

email:    your.email@example.org

version:  0.0.1

language: en

narrator: US English Female

comment:  A minimal LiaScript template for quick experimentation.

link:     https://cdn.jsdelivr.net/chartist.js/latest/chartist.min.css

script:   https://cdn.jsdelivr.net/chartist.js/latest/chartist.min.js
-->

# Programiranje SQL

Spoznali boste osnove SQL programiranja.

## Text Formatting

**Bold**, *italic*, ***bold+italic***

~Strikethrough~, ~~underline~~, ^superscript^

`inline code`

## Headings

```markdown
# H1 - Course Title
## H2 - Section (new slide)
### H3 - Subsection
#### H4 - Sub-subsection
```

## Lists

**Unordered**

- Item 1
- Item 2
  - Nested item
  - Another nested

**Ordered**

1. First step
2. Second step
   1. Sub-step A
   2. Sub-step B

**Tasks**

- [ ] Todo
- [x] Done

## Links

[Link text](https://liascript.github.io)

[Section link](#text-formatting)

## Blockquotes

> Simple blockquote
>
> > Nested blockquotes
> > are possible too...

> Quote with citation
>
> -- Author Name

## Math

Inline: $a^2 + b^2 = c^2$

Display:

$$
\int_0^1 x^2 \, dx = \frac{1}{3}
$$

Multi-line:

$$
\begin{aligned}
f(x) &= x^2 + 2x + 1 \\
     &= (x + 1)^2
\end{aligned}
$$

Matrix:

$$
\begin{pmatrix}
1 & 0 \\
0 & 1
\end{pmatrix}
$$

Chemistry: $\ce{H2O}$ or $\ce{CO2 + C -> 2 CO}$

## Tables

| Left | Center | Right |
| :--- | :----: | ----: |
| A    |   B    |     C |
| D    |   E    |     F |
| H    |   I    |     J |

## Multimedia

**Images**

![Alt text](https://picsum.photos/300/200)

**Audio**

?[Audio](https://bigsoundbank.com/UPLOAD/mp3/1068.mp3)

**Video**

!?[YouTube Video](https://www.youtube.com/watch?v=rbqm6MN0We4)

### Galleries

![Image 1](https://picsum.photos/200/150?1) ![Image 2](https://picsum.photos/200/150?2) ![Image 3](https://picsum.photos/200/150?3)

### QR Code

[qr-code](https://liascript.github.io "Scan me")

### oEmbed

??[SketchFab 3D Model](https://sketchfab.com/3d-models/phoenix-bird-844ba0cf144a413ea92c779f18912042)

## Animations & Text-to-Speech

     {{0}}
Step 0: Appears first

     {{1}}
Step 1: Appears second

     {{2-3}}
Steps 2-3: Visible from step 2, disappears at step 4

     {{4}}
Step 4: Appears last

### With narration

     --{{0}}--
This text is spoken when step 0 appears.

     {{0}}
First content

     --{{1 UK English Female}}--
This uses a different voice for step 1.

     {{1}}
Second content

     --{{2 French Female}}--
Ceci est parlé en français.

     {{2}}
!?[One document multiple representations](https://www.youtube.com/watch?v=saxAFw7XpjI)

**Inline animations:**

Always visible, but {1}{this appears on step 1}, and {2}{this on step 2}.

## Styling

<!-- style="color: red; font-weight: bold;" -->
Styled the entire block.

Style only One<!-- style="color: blue;" --> element

## Diagrams

### ASCII 1

                                  Diagram Title
    1.5 |                                  DOTS
        |                 ***
      y |               *     *
      - |         r r r*r r r r*r r r
      a |             *         *
      x |            *           *
      i |     B B B * B B B B B B * B B B
      s |         *                 *
        | *  * *                       * *  *
   -1.0 +------------------------------------
        0            x-axis                 1


### ASCII 2

```ascii
 .---------------.
(      Start      )
 '-------+-------'
         |
         v
    +----+----+      .----------.
    |  Input  |----->| Process  |
    +---------+      '-----+----'
                          /
                         /
                        /
        +--------------+---+
        |                  |
        v                  v
   +----+----+       +-----+-----+
   | Success |       |   Error   |
   +---------+       +-----------+
```

### Data Visualization

__Line Charts__

| Year | Sales | Profit |
| :--: | :---: | :----: |
| 2018 | 1000  |  500   |
| 2019 | 1500  |  700   |
| 2020 | 1200  |  400   |
| 2022 | 1800  |  890   |
| 2023 | 2000  |  999   |

__Bar Charts__

| Animal          | Weight (kg) | Lifespan (years) | Mitogen |
| --------------- | -----------:| ----------------:| -------:|
| Mouse           |       0.028 |                2 |      95 |
| Flying squirrel |       0.085 |               15 |      50 |
| Brown bat       |       0.020 |               30 |      10 |
| Sheep           |          90 |               12 |      95 |
| Human           |          68 |               70 |      10 |

__Pie Charts__

| Music Style 1994 | Classic | Country | Reggae | Hip-Hop | Hard Rock | Samba |
|:---------------- | -------:| -------:| ------:| -------:| ---------:| -----:|
| Student Rating   |      50 |      50 |    100 |     200 |       350 |   250 |

__Radar Charts__

| Animal          | Weight (kg) | Lifespan (years) | Mitogen |
| --------------- | -----------:| ----------------:| -------:|
| Mouse           |       0.028 |                2 |      95 |
| Flying squirrel |       0.085 |               15 |      50 |
| Brown bat       |       0.020 |               30 |      10 |

## Quizzes

### Text Input

What is 2 + 2?

    [[4]]

### Multiple Choice

    [[X]] Correct
    [[ ]] Wrong
    [[X]] Also correct

### Single Choice

    [(X)] Correct
    [( )] Wrong
    [( )] Also wrong

### Selection

    [[ Option A | (Option B) | Option C ]]

### With Hints

    [[42]]
    [[?]] First hint
    [[?]] Second hint

### With Solution

    [[answer]]
****************************************

Explanation of the solution goes here.

****************************************

### Gap Text

Fill in the [[ blank ]] words in this [[ sentence ]].

You can also use selection: [[(one)|two|three]] and [[(another)|choice]].

## Executable Code

```javascript
// Your code here
let x = 5;
let y = 10;
console.log("Sum:", x + y);

x + y  // Return value
```
<script>@input</script>

### Multi-File Code

``` js     -script.js
let result = data.value * 2;
"Result: " + result
```
``` json    +data.json
{
  "value": 21
}
```
<script>
  let data = @input(1);
  eval(`@input(0)`);
</script>

### Charts with Chartist

```javascript
new Chartist.Line('#chart1', {
  labels: [1, 2, 3, 4, 5],
  series: [[12, 9, 7, 8, 5]]
});
```
<script>@input</script>

<div class="ct-chart ct-golden-section" id="chart1"></div>

### JavaScript

The $\sqrt{2} = $ <script>Math.pow(2, 0.5)</script>

#### Weather API Example

longitude: <script default="13.33125" input="range" output="longitude">@input</script>

latitude: <script default="50.92558" input="range" output="latitude">@input</script>

<script run-once="true" style="display: block">
  fetch("https://api.open-meteo.com/v1/forecast?latitude=@input(`latitude`)&longitude=@input(`longitude`)&hourly=temperature_2m")
    .then(response => response.json())
    .then(data => {
      let table = "<!-- data-show data-type='line' data-title='Open-Meteo Weather API' -->\n"

      table += "| Time | Temperature |\n"
      table += "| ---- | ----------- |\n"

      for (let i=0; i < data.hourly.time.length; i++) {
        table += "| " + data.hourly.time[i] + " | " + data.hourly.temperature_2m[i] + " |\n"
      }
      send.lia("LIASCRIPT: "+table) }
    )
    .catch(e => {
      send.lia("ups, something went wrong")
    })
  "waiting for the weather"
</script>

## Surveys

Rate this course:

    [(1)] ⭐
    [(2)] ⭐⭐
    [(3)] ⭐⭐⭐
    [(4)] ⭐⭐⭐⭐
    [(5)] ⭐⭐⭐⭐⭐

Feedback:

    [[___]]

## Footnotes

Text with footnote[^1]

[^1]: Footnote content

## Publishing

1. Push to GitHub
2. Get raw URL: `https://raw.githubusercontent.com/user/repo/main/README.md`
3. Share: `https://liascript.github.io/course/?YOUR_RAW_URL`


**Build your course from here! 🚀**
