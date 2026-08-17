## All CSS Units and Pixel Conversion
### Adebayo Toheeb Adekunle
#### Absolute Units

| Unit | Name             | Conversion         | Pixel Equivalent |
|------|------------------|---------------------|-------------------|
| px   | Pixel            | Base unit           | 1px               |
| in   | Inch             | 1in = 96px          | 96px              |
| cm   | Centimeter       | 1cm = 96/2.54px     | ≈ 37.8px          |
| mm   | Millimeter       | 1mm = 1/10 cm       | ≈ 3.78px          |
| q    | Quarter-mm       | 1q = 1/40 cm        | ≈ 0.945px         |
| pt   | Point            | 1pt = 1/72in        | ≈ 1.333px         |
| pc   | Pica             | 1pc = 12pt          | 16px              |

#### Relative Units (assuming 16px base font-size)

| Unit | Name                | Conversion                          | Pixel Equivalent (approx.) |
|------|---------------------|--------------------------------------|------------------------------|
| em   | Element font-size   | 1em = parent/element font-size       | 16px                         |
| rem  | Root font-size      | 1rem = root (html) font-size         | 16px                         |
| %    | Percentage          | Relative to parent property          | Varies (e.g. 100% = 16px for font-size) |
| ex   | x-height            | ≈ 0.5em (font-dependent)             | ≈ 8px                        |
| ch   | Width of "0"        | ≈ 0.5–0.6em (font-dependent)         | ≈ 8px                        |
| lh   | Line-height         | Relative to element's line-height    | Varies (e.g. 1lh ≈ 24px if line-height: 1.5) |

#### Viewport Units (assuming 1920×1080 viewport)

| Unit  | Name                     | Conversion            | Pixel Equivalent |
|-------|--------------------------|-------------------------|-------------------|
| vw    | 1% of viewport width     | 1vw = viewport width / 100  | 19.2px       |
| vh    | 1% of viewport height    | 1vh = viewport height / 100 | 10.8px       |
| vmin  | 1% of smaller dimension  | min(vw, vh)              | 10.8px          |
| vmax  | 1% of larger dimension   | max(vw, vh)              | 19.2px          |

### CSS Selectors Reference

### Basic Selectors

| Selector       | Description                          | Example              |
|----------------|---------------------------------------|-----------------------|
| `*`            | Universal selector — all elements     | `* { margin: 0; }`   |
| `element`      | Type selector — all elements of a tag | `p { }`               |
| `.class`       | Class selector                        | `.btn { }`            |
| `#id`          | ID selector                           | `#header { }`         |
| `element.class`| Combines type and class               | `p.intro { }`         |

### Grouping

| Selector   | Description                     | Example            |
|------------|-----------------------------------|----------------------|
| `A, B`     | Selector list — matches A or B    | `h1, h2 { }`         |

### Combinators

| Selector   | Description                                   | Example         |
|------------|-------------------------------------------------|-------------------|
| `A B`      | Descendant — B inside A, any depth              | `div p { }`       |
| `A > B`    | Child — B is a direct child of A                | `ul > li { }`     |
| `A + B`    | Adjacent sibling — B immediately follows A      | `h1 + p { }`      |
| `A ~ B`    | General sibling — B follows A, same parent      | `h1 ~ p { }`      |
| `A \|\| B`   | Column combinator — table column (rare)         | `col \|\| td { }`   |

### Attribute Selectors

| Selector             | Description                                  | Example                     |
|-----------------------|-----------------------------------------------|-------------------------------|
| `[attr]`              | Has the attribute                             | `[disabled] { }`             |
| `[attr=value]`        | Exact value match                             | `[type="text"] { }`          |
| `[attr~=value]`       | Value in a space-separated list               | `[class~="btn"] { }`         |
| `[attr\|=value]`       | Value or starts with value followed by `-`    | `[lang\|="en"] { }`           |
| `[attr^=value]`       | Starts with value                             | `[href^="https"] { }`        |
| `[attr$=value]`       | Ends with value                               | `[href$=".pdf"] { }`         |
| `[attr*=value]`       | Contains value                                | `[href*="example"] { }`      |
| `[attr=value i]`      | Case-insensitive match                        | `[type="text" i] { }`        |
| `[attr=value s]`      | Case-sensitive match                          | `[type="text" s] { }`        |

