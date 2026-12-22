Here's the chart code, one piece at a time.

## 1. Import a helper

```python
import matplotlib.ticker as mticker
```
- `import` loads extra tools into Python.
- `matplotlib.ticker` controls how the numbers on an axis look, its "tick labels".
- `as mticker` gives it a short nickname so you don't have to type the long name each time.
- It's used later to show `40000` as `$40,000`.

## 2. Choose the order of the boxes

```python
order = ["Data Scientist", "Data Engineer", "Data Analyst"]
```
- This makes a **list** (square brackets) of the three roles.
- It's used later to tell Seaborn which box goes first, second and third, from highest to lowest median salary.
- Without it, Seaborn picks its own order.

## 3. Calculate the median salary for each role

```python
medians = data_compensation.groupby("latest_job_role")["salary_usd"].median()
```
Read it from left to right:
- `data_compensation`: the table you made earlier.
- `.groupby("latest_job_role")`: puts the rows into groups, one per job role.
- `["salary_usd"]`: within each group, look only at the salary column.
- `.median()`: find the middle value of each group.

The result looks like this:
```
Data Analyst       7500
Data Engineer     25000
Data Scientist    25000
```
To get one value, write `medians["Data Analyst"]`, which gives `7500`.

## 4. Create an empty chart

```python
fig, ax = plt.subplots(figsize=(9, 5))
```
- `plt.subplots()` creates a blank figure.
- It gives back **two things**, and both are stored at once:
  - `fig`: the whole image, like the sheet of paper.
  - `ax`: the drawing area inside it, with the axes, where the chart goes.
- `figsize=(9, 5)` sets the size: 9 wide by 5 tall, in inches.

## 5. Draw the box plot

```python
sns.boxplot(
    data=data_compensation,
    x="latest_job_role",
    y="salary_usd",
    order=order,
    color="#257de0",
    width=0.5,
    showfliers=False,
    medianprops={"color": "white", "linewidth": 2},
    ax=ax,
)
```
`sns.boxplot(...)` is the Seaborn function that draws box plots. Each line inside the brackets is a setting:

| Setting | Meaning |
|---|---|
| `data=data_compensation` | Which table to use |
| `x="latest_job_role"` | Column for the horizontal axis: one box per role |
| `y="salary_usd"` | Column for the vertical axis: the salary |
| `order=order` | Use the list from step 2 |
| `color="#257de0"` | Box colour, written as a hex code (this one is blue) |
| `width=0.5` | How wide each box is (1 = boxes touching) |
| `showfliers=False` | Don't draw outlier dots (the very high salaries) |
| `medianprops={...}` | Style the median line: white and 2 units thick |
| `ax=ax` | Draw on the drawing area from step 4 |

`{"color": "white", "linewidth": 2}` is a **dictionary**: pairs of *name: value* inside curly braces.

**How to read a box plot:**
- The **line inside the box** is the median: half the people earn more, half earn less.
- The **box** covers the middle 50% of people.
- The **whiskers** (thin lines) show the typical range of salaries.

## 6. Write the median next to each box

```python
for i, role in enumerate(order):
    ax.text(i + 0.27, medians[role], f"median ${medians[role]:,.0f}",
            ha="left", va="center", fontsize=10)
```
- `for ... in ...:` is a **loop**. The indented line runs once for each role.
- `enumerate(order)` gives each item **and** its position number:
  - 1st round: `i = 0`, `role = "Data Scientist"`
  - 2nd round: `i = 1`, `role = "Data Engineer"`
  - 3rd round: `i = 2`, `role = "Data Analyst"`
- `ax.text(x, y, text)` writes text on the chart at a position:
  - **x = `i + 0.27`**: Seaborn places the boxes at positions 0, 1 and 2. Adding 0.27 moves the text just to the right of each box.
  - **y = `medians[role]`**: the same height as the median line.
  - **The text**: `f"median ${medians[role]:,.0f}"` is an **f-string**. The part in `{}` is replaced by the value. `:,.0f` means "add thousands commas and show no decimals", so `25000.0` becomes `25,000`. The `$` before it is just a normal dollar sign.
- `ha="left"`: the text starts at that point. `va="center"`: the text is centred vertically on the line.
- `fontsize=10`: text size.

## 7. Title and axis labels

```python
ax.set_title("Data Analysts Earn Far Less Than Data Scientists and Data Engineers",
             fontsize=14, loc="left", pad=12)
ax.set_xlabel("Job role")
ax.set_ylabel("Yearly compensation (USD)")
```
- `set_title`: the heading above the chart. `loc="left"` aligns it to the left, and `pad=12` adds space below it.
- `set_xlabel` / `set_ylabel`: the labels under the x-axis and beside the y-axis. Put the **unit** in the label, here "(USD)".

## 8. Format the y-axis numbers as dollars

```python
ax.yaxis.set_major_formatter(mticker.StrMethodFormatter("${x:,.0f}"))
```
- `ax.yaxis` is the vertical axis.
- `set_major_formatter(...)` changes how its numbers are displayed.
- `"${x:,.0f}"` is a template. `x` stands for each tick value, so `40000` becomes `$40,000`.

## 9. Make it look cleaner

```python
ax.grid(axis="y", color="#e5e5e5", linewidth=0.8)
ax.set_axisbelow(True)
sns.despine(left=True)
```
- `ax.grid(...)`: adds light grey horizontal lines (`axis="y"`) so it's easier to read off values.
- `set_axisbelow(True)`: puts the grid lines **behind** the boxes, not on top.
- `sns.despine(left=True)`: removes the frame around the chart (top, right and left edges) for a cleaner look.

## 10. Add a source note at the bottom

```python
fig.text(0.01, 0.01,
         "Source: Kaggle DS Survey 2020. Lower bound of each salary band. "
         "Outliers above the whiskers (up to $500k) hidden.",
         fontsize=8, color="#666666")
```
- `fig.text` writes on the **whole image**, not inside the chart. Here the position is a fraction of the image: `(0.01, 0.01)` means bottom-left corner.
- Two strings written next to each other are joined into one. That lets you split long text over two lines.
- Small grey text (`fontsize=8`, `#666666`) so it doesn't distract.
- It tells readers what was simplified. Being honest about this is part of a good chart.

## 11. Fix the spacing and show the chart

```python
plt.tight_layout(rect=(0, 0.03, 1, 1))
plt.show()
```
- `tight_layout`: automatically adjusts spacing so labels don't overlap or get cut off. `rect=(0, 0.03, 1, 1)` leaves a small gap at the bottom for the source note.
- `plt.show()`: displays the finished chart.

## Summary
1. **Prepare**: set the order and calculate the medians.
2. **Draw**: create the canvas, then the box plot.
3. **Explain**: median labels, title, axis labels.
4. **Polish**: dollar format, grid, no frame, source note.
5. **Show** the chart.






## *// Challenge 2: a+b *//

I've added both Challenge 2 plots to the notebook. Run the cells in order, because Plot 2b reuses the short country names set up in Plot 2a. That also means the notebook now uses all three libraries: Seaborn in Challenge 1, Plotly in 2a and Matplotlib in 2b.

## Plot 2a: top 10 countries by gender (Plotly, interactive)
- **Chart:** a stacked horizontal bar for each country, with India at the top. Men are blue, women are orange, and other or not stated is grey.
- **"% women" labels:** written at the end of each bar.
- **Hover:** shows the exact count and percentage for each segment.
- **Title:** *"Men Outnumber Women in Every Top-10 Country; Japan Has the Smallest Share of Women"*
- **Checked:** the code runs and India comes out on top. I couldn't render the chart as an image here, so look over its layout when you run it.

## Plot 2b: top 10 countries by number of women (Matplotlib)
- **Chart:** an orange horizontal bar for each country, with the count written at the end of each bar.
- **Title:** *"India Has More Women Respondents Than the Next Nine Countries Combined"*. India has 1,289 women; the next nine countries have 1,134 together.
- **Checked:** I drew this one and looked at it. No labels overlap.

## Two changes to the starter approach
1. **I left out "Other" as a country.** In the starter code's top 10, "Other" came third. It isn't a real country: the survey uses it for all small countries together. Without it, Turkey moves into the top 10.
2. **I combined three gender groups:** "Prefer not to say", "Prefer to self-describe" and "Nonbinary" are now one "Other / not stated" group. Together they're about 2% of respondents, so separate segments would be too thin to see.

## Answer for Checkpoint C, question 2
**Turkey has the highest share of women in the top 10, at 25%.** India (22%) and the USA (22%) come next. Japan has the lowest share, at 7%.

Want me to explain this code line by line too, like the Challenge 1 code?‚



## Here's the Challenge 2 code, step by step. Ideas already covered in the Challenge 1 explanation, such as `fig, ax`, f-strings and loops, get a short reminder only.

# Plot 2a: top 10 countries by gender (Plotly)

## 1. Remove the "Other" country group

```python
countries = df[df["county_residence"] != "Other"]
```
- `df["county_residence"] != "Other"` checks every row. It gives `True` if the country is **not** "Other" and `False` if it is.
- `df[...]` keeps only the `True` rows. This is called filtering.
- `!=` means "is not equal to". The opposite is `==`, "is equal to".
- The result, `countries`, is the full table without the "Other" rows.

## 2. Find the 10 biggest countries

```python
top_10_countries = countries["county_residence"].value_counts().head(10).index.tolist()
```
Read it from left to right:
- `countries["county_residence"]`: take the country column.
- `.value_counts()`: count the people in each country, largest first.
- `.head(10)`: keep the top 10.
- `.index`: take only the **names** (India, USA, ...), not the counts.
- `.tolist()`: turn the names into a normal Python list.

## 3. Keep only people from those 10 countries

```python
df_top10 = countries[countries["county_residence"].isin(top_10_countries)].copy()
```
- `.isin(list)` asks "is this row's country in my list?" and gives `True` or `False`.
- Only the `True` rows are kept.
- `.copy()` makes an independent table, so adding columns to it in the next steps causes no warnings.

## 4. Shorten long country names

```python
short_names = {
    "United States of America": "USA",
    "United Kingdom of Great Britain and Northern Ireland": "UK",
}
df_top10["country"] = df_top10["county_residence"].replace(short_names)
```
- `short_names` is a **dictionary**: pairs of `"old name": "new name"`.
- `.replace(short_names)` swaps every old name for its new name and leaves all other names as they are.
- The result goes into a **new column** called `country`. The original column isn't changed.
- This stops long names from squashing the chart.

## 5. Combine the small gender groups

```python
df_top10["gender_group"] = df_top10["gender"].replace({
    "Prefer not to say": "Other / not stated",
    "Prefer to self-describe": "Other / not stated",
    "Nonbinary": "Other / not stated",
})
```
- This uses the same `.replace()` idea, but three different values all become the same new value.
- After this, `gender_group` has only three possible values: `Man`, `Woman` and `Other / not stated`.
- The dictionary is written directly inside the brackets instead of being saved to a variable first. Both ways work.

## 6. Count people per country and gender

```python
gender_counts = (
    df_top10.groupby(["country", "gender_group"])
    .size()
    .reset_index(name="respondents")
)
```
- The **round brackets** around the whole thing let you split one long command over several lines. Python treats it as one line.
- `.groupby(["country", "gender_group"])` makes a group for every **combination**: India + Man, India + Woman, USA + Man, and so on.
- `.size()` counts the rows in each group.
- `.reset_index(name="respondents")` turns the result back into a normal table and names the count column `respondents`.

The result looks like this:

| country | gender_group | respondents |
|---|---|---|
| Brazil | Man | 599 |
| Brazil | Woman | 93 |
| ... | ... | ... |

## 7. Calculate each group's percentage within its country

```python
country_totals = gender_counts.groupby("country")["respondents"].transform("sum")
gender_counts["share"] = gender_counts["respondents"] / country_totals * 100
```
- `.groupby("country")["respondents"]` groups the rows by country and looks at the counts.
- `.transform("sum")` adds up each country's total and writes that total **on every row of that country**.
  - Compare it with `.sum()`, which gives one row per country.
  - `.transform()` keeps the same number of rows, so you can divide row by row.
- Next, divide each count by its country's total and multiply by 100 to get a percentage.
  - **Example:** Brazil has 93 women and 694 people in total, so 93 ÷ 694 × 100 = 13.4%.
- The result is saved in a new column called `share`.

## 8. Set the country order

```python
country_order = df_top10["country"].value_counts().index.tolist()
```
- This is the same pattern as step 2: a list of country names, largest first.
- It's used to sort the bars.

## 9. Draw the stacked bar chart

```python
fig = px.bar(
    gender_counts,
    x="respondents",
    y="country",
    color="gender_group",
    orientation="h",
    barmode="stack",
    category_orders={...},
    color_discrete_map={...},
    custom_data=["share"],
    title="...",
    labels={...},
)
```
`px.bar` is Plotly's bar chart function, and `px` is the nickname for `plotly.express`. Each setting:

| Setting | Meaning |
|---|---|
| `gender_counts` | Which table to use |
| `x="respondents"` | Bar length: the number of people |
| `y="country"` | One bar per country |
| `color="gender_group"` | Split each bar into coloured parts, one per gender group |
| `orientation="h"` | **H**orizontal bars, so country names are easy to read |
| `barmode="stack"` | Put the coloured parts end to end in one bar (`"group"` would put them side by side) |
| `category_orders` | The order of the countries (biggest at the top) and of the colours (Man, Woman, Other) |
| `color_discrete_map` | Which colour each group gets: blue, orange and grey |
| `custom_data=["share"]` | Attach the percentage to each bar part so the hover box can show it |
| `title` | The heading. It states a finding |
| `labels` | Nicer names for the axes and legend than the raw column names. `""` means no label |

**Plotly vs Matplotlib:** in Plotly you pass everything in **one function call**. In Matplotlib you draw first and then call separate methods like `ax.set_title()`.

## 10. Customise the hover box and bar edges

```python
fig.update_traces(
    hovertemplate="<b>%{y}</b><br>%{fullData.name}: %{x:,} respondents (%{customdata[0]:.1f}%)<extra></extra>",
    marker_line_color="white",
    marker_line_width=1,
)
```
- `update_traces` changes the settings of the bars after they've been created. Plotly calls each coloured group a "trace".
- `hovertemplate` controls the text that appears when you move the mouse over a bar.
  - `%{y}`: the country.
  - `%{fullData.name}`: the gender group.
  - `%{x:,}`: the count, with thousands commas.
  - `%{customdata[0]:.1f}`: the percentage from step 7, with 1 decimal place.
  - `<b>...</b>`: bold. `<br>`: new line. These are small pieces of HTML.
  - `<extra></extra>`: hides an extra grey box that Plotly adds by default.
- `marker_line_color="white"` and `marker_line_width=1` add a thin white line between the coloured parts so they're easy to tell apart.

The hover box looks like this:
> **Brazil**
> Woman: 93 respondents (13.4%)

## 11. Write "% women" next to each bar

```python
women_share = (
    gender_counts[gender_counts["gender_group"] == "Woman"]
    .set_index("country")["share"]
)
totals = df_top10["country"].value_counts()
```
- First, keep only the "Woman" rows.
- `.set_index("country")` makes the country names the row labels. Then `women_share["Japan"]` gives Japan's percentage directly.
- `["share"]` keeps only the percentage column.
- `totals` is the total number of people per country. It tells us where each bar ends.

```python
for country in country_order:
    fig.add_annotation(
        x=totals[country], y=country,
        text=f"{women_share[country]:.0f}% women",
        showarrow=False, xanchor="left", xshift=6,
        font=dict(size=11, color="#666666"),
    )
```
- The loop runs once per country.
- `fig.add_annotation` puts a piece of text on the chart.
  - `x=totals[country]`: at the end of the bar.
  - `y=country`: on that country's row.
  - `text=...`: an f-string such as `"22% women"`. `:.0f` means no decimals.
  - `showarrow=False`: plain text, without an arrow pointing to it.
  - `xanchor="left"`: the text **starts** at that point.
  - `xshift=6`: moves the text 6 pixels to the right so it doesn't touch the bar.
  - `font=dict(...)`: small grey text. `dict(size=11)` is another way to write `{"size": 11}`.

## 12. Final layout settings and show

```python
fig.update_layout(
    template="plotly_white",
    height=500,
    legend=dict(orientation="h", y=1.08, x=0, title_text=""),
    xaxis=dict(tickformat=",", range=[0, totals.max() * 1.15]),
    title_font_size=16,
)
fig.show()
```
- `update_layout` changes the overall chart: background, size, legend and axes.
- `template="plotly_white"`: a clean white background.
- `height=500`: the chart is 500 pixels tall.
- `legend=dict(...)`: puts the colour legend in a horizontal row (`orientation="h"`) at the top left. `y=1.08` places it just above the chart, and `title_text=""` removes the word "Gender" in front of it.
- `xaxis=dict(...)`:
  - `tickformat=","`: shows `5,000` instead of `5000`.
  - `range=[0, totals.max() * 1.15]`: the axis goes from 0 to 15% beyond the longest bar. That leaves room for India's "% women" label.
- `fig.show()`: displays the interactive chart.

# Plot 2b: top 10 countries by number of women (Matplotlib)

## 1. Keep only women, without "Other"

```python
women = df[(df["gender"] == "Woman") & (df["county_residence"] != "Other")]
```
- This uses **two conditions at once**:
  - `df["gender"] == "Woman"`: the person is a woman.
  - `df["county_residence"] != "Other"`: the country isn't "Other".
- `&` means **and**: both conditions must be `True`.
- Each condition **needs its own round brackets**, or Python gives an error.
- If you ever want **or**, use `|`.

## 2. Count women per country

```python
women_by_country = (
    women["county_residence"]
    .replace(short_names)
    .value_counts()
    .head(10)
)
```
- Take the country column and shorten the names. `short_names` comes from Plot 2a, so run that cell first.
- `.value_counts()`: count the women per country, largest first.
- `.head(10)`: keep the top 10.
- The result is a **Series**: country names as labels and counts as values.

## 3. Reverse the order

```python
women_by_country = women_by_country.sort_values()
```
- `.sort_values()` sorts from **smallest to largest**.
- **Why:** Matplotlib's `barh` draws the **first** item at the **bottom**. Sorting smallest-first puts the largest bar, India, at the top.
- Plotly in Plot 2a handled this automatically. Matplotlib doesn't.

## 4. Draw the bars

```python
fig, ax = plt.subplots(figsize=(9, 5))
bars = ax.barh(women_by_country.index, women_by_country.values, color="#f47230", height=0.6)
```
- `fig, ax = plt.subplots(...)`: a blank chart, as in Challenge 1.
- `ax.barh(...)`: **b**ar chart, **h**orizontal.
  - First value: the labels on the y-axis, the country names (`.index`).
  - Second value: the bar lengths, the counts (`.values`).
  - `color="#f47230"`: orange, the same colour as "Woman" in Plot 2a, so the two charts match.
  - `height=0.6`: bar thickness (1 = bars touching).
- `bars = ...` saves the bars in a variable so the next step can add labels to them.

## 5. Write the number at the end of each bar

```python
ax.bar_label(bars, labels=[f"{v:,}" for v in women_by_country.values],
             padding=4, fontsize=10, color="#191919")
```
- `ax.bar_label` writes a label at the end of each bar.
- `[f"{v:,}" for v in ...]` is a **list comprehension**, a short way to build a list. In words: "for each count `v`, make the text with thousands commas". The result is `["69", "71", ..., "1,289"]`.
- `padding=4`: a small gap between the bar and the number.
- `color="#191919"`: near-black text.

## 6. Title and axis label

```python
ax.set_title("India Has More Women Respondents Than the Next Nine Countries Combined",
             fontsize=14, loc="left", pad=12)
ax.set_xlabel("Number of women respondents")
```
- These work the same as in Challenge 1. The title states the finding.
- There's no y-label, because the country names explain themselves.

## 7. Remove clutter

```python
for side in ["top", "right", "bottom"]:
    ax.spines[side].set_visible(False)
ax.tick_params(axis="x", bottom=False, labelbottom=False)
ax.tick_params(axis="y", length=0)
```
- **Spines** are the four lines that frame a chart. The loop hides the top, right and bottom ones and keeps the left line as a baseline for the bars.
- `tick_params(axis="x", ...)` hides the x-axis tick marks and numbers. They aren't needed, because every bar already shows its exact number.
- `tick_params(axis="y", length=0)` removes the small dashes next to the country names.
- **Rule of thumb:** if a line or number doesn't help the reader, remove it.

## 8. Source note, spacing, show

```python
fig.text(0.01, 0.01, "Source: Kaggle DS Survey 2020. 'Other' (grouped small countries) excluded.",
         fontsize=8, color="#666666")
plt.tight_layout(rect=(0, 0.03, 1, 1))
plt.show()
```
- These are the same three steps as at the end of Challenge 1: a small grey note at the bottom left, automatic spacing, then display.
- The note tells readers that "Other" was left out.

# The new ideas in Challenge 2

| Idea | Where | What it does |
|---|---|---|
| `!=` and `&` | Filtering | "Not equal" and "and" for combining conditions |
| `.replace(dict)` | Steps 4–5 | Swap values using a lookup dictionary |
| `groupby` on two columns | Step 6 | Count every combination, such as country + gender |
| `.transform("sum")` | Step 7 | A group total on every row, so you can calculate percentages |
| `px.bar(..., barmode="stack")` | Step 9 | A stacked bar chart in one call |
| `hovertemplate` | Step 10 | Custom hover text (interactive charts only) |
| `sort_values()` before `barh` | 2b step 3 | Gets the largest bar to the top in Matplotlib |
| List comprehension | 2b step 5 | Build a list in one line |





## 3rd CHALLENGE

Here's the Challenge 3 code, step by step. Ideas from Challenges 1 and 2, such as `fig, ax`, `groupby`, `.size()`, `px.bar` settings and `hovertemplate`, get a short reminder only.

# The starter code (already in the notebook)

```python
no_python = df[df["programming_language_recommended"] != "Python"].copy()
lang_counts = no_python["programming_language_recommended"].value_counts().reset_index()
lang_counts.columns = ["language", "count"]
```
- **Line 1:** keeps every row where the language is **not** Python.
- **Line 2:** counts each language, largest first. `.reset_index()` turns the result into a table with two columns.
- **Line 3:** renames those two columns to `language` and `count`.

The result, `lang_counts`, looks like this:

| language | count |
|---|---|
| R | 1259 |
| SQL | 849 |
| C++ | 325 |
| ... | ... |

Both plots use this table, so **run this cell first**.

# Plot 3a: overall ranking (Seaborn)

## 1. Find the #2 language

```python
second_language = lang_counts["language"].iloc[0]
```
- `lang_counts["language"]` takes the column of language names.
- `.iloc[0]` takes the item at **position 0**, the first row. Python counts from 0, not 1.
- Python has been removed, so the first row is the overall #2 language: `"R"`.
- **Why not just write `"R"`?** If the data changed, the code would still highlight the correct language automatically.

## 2. Choose a colour for every bar

```python
colours = {lang: "#d4d4d4" for lang in lang_counts["language"]}
colours[second_language] = "#257de0"
```
- **Line 1** is a **dictionary comprehension**. It works like the list comprehension in Challenge 2, but builds a dictionary. In words: "for every language, make the pair *language: grey*". The result is `{"R": "#d4d4d4", "SQL": "#d4d4d4", ...}`.
- **Line 2** changes one entry: R becomes blue.
- **The result:** one blue bar, all the others grey.
- **Why do this?** Colour draws the eye. Using it on **one** bar tells the reader where to look: "this is the answer". Ten different colours would just be noise.

## 3. Draw the bars

```python
fig, ax = plt.subplots(figsize=(9, 5))
sns.barplot(
    data=lang_counts,
    x="count",
    y="language",
    hue="language",
    palette=colours,
    legend=False,
    width=0.6,
    ax=ax,
)
```
- `fig, ax = ...` creates a blank chart, as in Challenge 1.
- `sns.barplot` is Seaborn's bar chart function.

| Setting | Meaning |
|---|---|
| `data=lang_counts` | Which table to use |
| `x="count"` | Bar length |
| `y="language"` | One bar per language. Putting the names on the y-axis makes the bars horizontal automatically |
| `hue="language"` | Colour the bars by language |
| `palette=colours` | Use the colour dictionary from step 2 |
| `legend=False` | No legend, because the names are already on the y-axis |
| `width=0.6` | Bar thickness |
| `ax=ax` | Draw on our chart |

**Why `hue` and `legend=False`?** Seaborn only applies a `palette` when `hue` is set. So we set `hue` to the same column as `y`, then hide the legend it would otherwise add. This is a common Seaborn trick for giving each bar its own colour.

**No `sort_values()` here:** in Challenge 2b, Matplotlib's `barh` needed sorting to put the biggest bar on top. Seaborn draws in **table order**, first row at the top, and the table is already sorted largest-first.

## 4. Write the number at the end of each bar

```python
for container in ax.containers:
    ax.bar_label(container, fmt="{:,.0f}", padding=4, fontsize=10, color="#191919")
```
- When Seaborn draws bars, it saves them in groups called **containers**, stored in `ax.containers`.
- Because of `hue`, there can be several groups, so the loop labels each one.
- `ax.bar_label` writes the value at the end of each bar. You saw it in Challenge 2b.
- `fmt="{:,.0f}"` sets the number format: commas and no decimals, so `1259.0` becomes `1,259`.

## 5. Title and labels

```python
ax.set_title("R Is the Most Recommended Language After Python, Followed by SQL",
             fontsize=14, loc="left", pad=12)
ax.set_xlabel("Number of respondents recommending it as a first language")
ax.set_ylabel("")
```
- The title states the finding.
- The x-label says exactly what the number means.
- `set_ylabel("")` removes Seaborn's automatic y-label, the word "language", which isn't needed.

## 6. Remove clutter

```python
sns.despine(bottom=True)
ax.tick_params(axis="x", bottom=False, labelbottom=False)
ax.tick_params(axis="y", length=0)
```
- `sns.despine(bottom=True)` removes the frame lines. Top and right are removed by default, and `bottom=True` removes the bottom one too. The left line stays as a baseline.
- The two `tick_params` lines hide the x-axis numbers and the small dashes, as in Challenge 2b. Each bar already shows its number.

## 7. Source note, spacing, show

```python
fig.text(0.01, 0.01, "Source: Kaggle DS Survey 2020. Python (14,241 respondents) left out so the rest can be compared.",
         fontsize=8, color="#666666")
plt.tight_layout(rect=(0, 0.03, 1, 1))
plt.show()
```
- These work the same as before.
- The note explains **why** Python is missing: with 14,241 people, its bar would be 11 times longer than R's and all the other bars would be squashed.

# Plot 3b: comparison by job role (Plotly)

## 1. Starter code: the three roles without Python

```python
three_roles = ["Data Scientist", "Data Analyst", "Data Engineer"]
df_roles = df[
    (df["latest_job_role"].isin(three_roles))
    & (df["programming_language_recommended"] != "Python")
].copy()
```
- This has **two conditions joined by `&` (and)**, as in Challenge 2b:
  - the role is one of the three, **and**
  - the language isn't Python.

## 2. Why percentages? Find each role's total

```python
answered = df[
    df["latest_job_role"].isin(three_roles)
    & df["programming_language_recommended"].notna()
]
role_totals = answered["latest_job_role"].value_counts()
```
**The problem:** the roles have very different sizes.
- 2,603 Data Scientists
- 1,348 Data Analysts
- 417 Data Engineers

If you compare raw counts, Data Scientists always win just because there are more of them. A fair comparison asks what **percentage** of each role recommends each language.

**How the code fixes it:**
- `answered` keeps the people in the three roles who **answered** the question. `.notna()` means "is not empty".
  - **Python is included here on purpose.** "8% of Data Scientists recommend R" should mean 8% of **all** Data Scientists who answered, not 8% of those who didn't pick Python.
- `role_totals` counts the people per role. These are the numbers we divide by:
  ```
  Data Scientist    2603
  Data Analyst      1348
  Data Engineer      417
  ```

## 3. Count each language per role

```python
role_lang = (
    df_roles.groupby(["latest_job_role", "programming_language_recommended"])
    .size()
    .reset_index(name="count")
)
```
- This is the same pattern as Challenge 2a, step 6: count every **combination** of role and language.
- The result has one row per combination, such as *Data Analyst + SQL = 167*.

## 4. Turn counts into percentages

```python
role_lang["percent"] = role_lang["count"] / role_lang["latest_job_role"].map(role_totals) * 100
```
Work from the inside out:
- `role_lang["latest_job_role"].map(role_totals)` looks up each row's role in `role_totals` and swaps in that role's total. For a "Data Analyst" row, it gives `1348`.
  - `.map()` is like a lookup table: "replace this value with the matching value from there".
- Then divide the count by that total and multiply by 100.
  - **Example:** 167 ÷ 1,348 × 100 = **12.4%** of Data Analysts recommend SQL.
- The result goes into a new column called `percent`.

**`.map()` vs `.transform()`:** in Challenge 2a, `.transform("sum")` calculated each group's total from the same table. Here the totals come from a **different** table (`role_totals`), so we look them up with `.map()`.

## 5. Keep only the top 5 languages

```python
top_languages = lang_counts["language"].head(5).tolist()
role_lang = role_lang[role_lang["programming_language_recommended"].isin(top_languages)]
```
- **Line 1:** the 5 most recommended languages overall, `["R", "SQL", "C++", "C", "MATLAB"]`.
- **Line 2:** keeps only rows for those languages.
- **Why?** The other languages are all under 1%. With 11 languages × 3 roles you'd get 33 bars, too many to read.

## 6. Draw the grouped bar chart

```python
fig = px.bar(
    role_lang,
    x="programming_language_recommended",
    y="percent",
    color="latest_job_role",
    barmode="group",
    category_orders={...},
    color_discrete_map={...},
    custom_data=["count"],
    title="...",
    labels={...},
)
```
This is the same function as Challenge 2a, with these differences:

| Setting | Meaning |
|---|---|
| `x="programming_language_recommended"` | Languages along the bottom |
| `y="percent"` | Bar height is the percentage |
| `color="latest_job_role"` | One coloured bar per role |
| `barmode="group"` | Bars **side by side**, not stacked. Stacking percentages from different roles wouldn't make sense |
| `category_orders` | Languages in ranking order; roles always in the same order |
| `color_discrete_map` | Blue, orange and green for the three roles |
| `custom_data=["count"]` | Attach the number of people so the hover box can show it |
| `labels` | Readable axis names; `""` removes the legend title |

There's no `orientation="h"`: the bars are **vertical**. There are only 5 short language names, so they fit easily along the bottom.

## 7. Hover box and labels on the bars

```python
fig.update_traces(
    hovertemplate="<b>%{fullData.name}</b><br>%{x}: %{y:.1f}% (%{customdata[0]} people)<extra></extra>",
    marker_line_color="white",
    marker_line_width=2,
    texttemplate="%{y:.1f}%",
    textposition="outside",
)
```
- `hovertemplate` works like Challenge 2a's. It shows, for example:
  > **Data Analyst**
  > SQL: 12.4% (167 people)
- `marker_line_...` adds a white edge so the bars next to each other are clearly separated.
- **New: `texttemplate="%{y:.1f}%"`** writes the percentage **on** each bar with 1 decimal place.
- **New: `textposition="outside"`** puts that number **above** the bar instead of inside it.

With the numbers always visible, the chart still works when printed or shown as a static image.

## 8. Layout and show

```python
fig.update_layout(
    template="plotly_white",
    height=500,
    legend=dict(orientation="h", y=1.08, x=0),
    yaxis=dict(ticksuffix="%", range=[0, role_lang["percent"].max() * 1.2]),
    title_font_size=16,
)
fig.show()
```
- Most of this is the same as Challenge 2a.
- **New: `ticksuffix="%"`** adds a `%` sign after every y-axis number (`2%`, `4%`, ...).
- `range=[0, max × 1.2]` makes the y-axis 20% taller than the tallest bar, so the number above it isn't cut off.

# The new ideas in Challenge 3

| Idea | Where | What it does |
|---|---|---|
| `.iloc[0]` | 3a step 1 | Get an item by its **position** (0 = first) |
| Dictionary comprehension | 3a step 2 | Build a dictionary in one line |
| Highlight one bar | 3a step 2 | Grey for everything else, colour for the answer |
| `hue=` + `legend=False` | 3a step 3 | Seaborn trick to colour each bar separately |
| `ax.containers` | 3a step 4 | The groups of bars Seaborn drew |
| `.notna()` | 3b step 2 | "Is not empty" |
| Percentages instead of counts | 3b steps 2–4 | Fair comparison between groups of different sizes |
| `.map()` | 3b step 4 | Look up a value from another table |
| `barmode="group"` | 3b step 6 | Bars side by side instead of stacked |
| `texttemplate` / `textposition` | 3b step 7 | Numbers shown on the bars |
| `ticksuffix` | 3b step 8 | Add `%` to the axis numbers |



I've added both Challenge 3 plots to the notebook. Run the starter cell first, because both plots use its `lang_counts`. I drew both charts and checked them for overlapping labels.

## Plot 3a: overall ranking without Python (Seaborn)
- **Chart:** a horizontal bar for each language. R is blue and every other language is grey, so the answer stands out straight away. Each bar shows its count.
- **Title:** *"R Is the Most Recommended Language After Python, Followed by SQL"*
- **Result:** R has 1,259 recommendations and SQL has 849. C++ is a distant third with 325.

## Plot 3b: comparison by job role (Plotly, interactive)
- **Chart:** grouped bars for the top 5 languages, with one colour per role and the percentage shown above each bar.
- **Hover:** shows the exact percentage and the number of people behind it.
- **Title:** *"Data Scientists Pick R Second, but Data Analysts and Engineers Pick SQL"*
- **Why percentages, not counts:** the roles are very different sizes, with 2,603 Data Scientists and only 417 Data Engineers. Raw counts would make Data Scientists look as if they recommend everything more. So each bar is the **share of that role**. The base is everyone in the role who answered the question, including people who chose Python.

## Answer for Checkpoint C, question 3
**R is #2 overall, but the answer changes by role:**

| Role | #2 language | Runner-up |
|---|---|---|
| Data Scientist | R (8.3%) | SQL (7.2%), very close |
| Data Analyst | **SQL (12.4%)** | R (10.1%) |
| Data Engineer | **SQL (7.9%)** | R (3.6%), less than half |

R wins overall only because Data Scientists are the biggest group in the survey.

## Libraries used so far
| Challenge | Library |
|---|---|
| 1 | Seaborn |
| 2a | Plotly |
| 2b | Matplotlib |
| 3a | Seaborn |
| 3b | Plotly |

All three libraries are used, which answers Checkpoint C, question 4.