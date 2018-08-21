# Documentation Guidelines
*Amadeus style guide for writing consistent documentation*

- [1.0 Objective](#10-objective)
- [2.0 README Specifications](#20-readme-specifications)
  - [2.1 When to Write a README](#21-when-to-write-a-readme)
    - [2.2.1 Description and Table of Contents](#221-description-and-table-of-contents)
    - [2.2.2 Installation/Setup](#222-installationsetup)
    - [2.2.3 Running/Usage](#223-runningusage)
    - [2.2.4 Additional Sections](#224-additional-sections)
  - [2.2 Sections](#22-sections)
  - [2.3 Function Documentation](#23-function-documentation)
  - [2.4 Class Documentation](#24-class-documentation)
  - [2.5 Database Documentation](#25-database-documentation)
- [3.0 Inline Specifications](#30-inline-specifications)

## 1.0 Objective

As the codebase grows, so too does the need for well-written and consistent documentation. The objective of this guide is to provide framework for documenting code in both READMEs and inline.

## 2.0 README Specifications

**Documentation should be written using [Github Markdown](https://guides.github.com/features/mastering-markdown/).** The [Atom text editor](https://atom.io/) has great support for Github Markdown and can render it live while you are editing.

The README should be organized into sections with short but descriptive headers that make it easy to navigate.

[A skeleton for READMEs is provided in the repository for this wiki.](https://github.com/RNFinancial/developer-guidelines/blob/master/readme-skeleton.md)

### 2.1 When to Write a README

Generally speaking, a README should be included in any project that is going to be pushed to Git. **At minimum**, it should include the project name and a short description of what the project aims to do.

**If your project is going to be shared and used by other users**, more detailed documentation should be included in the README. It should be descriptive enough so that any user is able to install and use the code in the repository.

### 2.2 Sections

README documentation should include 3 sections:

1. The description and table of contents.
2. How to install/setup the code.
3. How to run/use the code.

Optional sections that provide further detail into how the specific pieces of code work can also be included. These sections should be logically grouped (i.e. functions belonging to the same module/file should be under one section).

#### 2.2.1 Description and Table of Contents

The first section of your documentation should include a short description as well as a table of contents. This will help users to quickly identify what the project does, and where they can find out more about the code that they are planning to use from it.

The table of contents should include at least all top level headers and go no further than 3 levels deep.


#### 2.2.2 Installation/Setup

This section should include information on how to get the code working on any machine. This could include code that can be run for installation or a list of packages that need to be installed.


#### 2.2.3 Running/Usage

This section should include short description on how to use the different features of the project. Code snippets should be included here to show examples of how to call the code.

Code snippets should use the correct syntax highlighting if available, the full list of supported languages and their can be found [here.](https://github.com/github/linguist/blob/master/lib/linguist/languages.yml)

#### 2.2.4 Additional Sections

If needed, sections can be added for detailing each function in the repository. These sections should be grouped according to the module/library/file that the functions and classes belong to.

**When to use:**

These additional sections should be included when intended usage extends past a few features. For example, a repo with a single script may not need any additional sections, but a repo that contains a library of functions should include information on how each of the functions are used.

**What to include:**

If additional sections are needed, all of the **public** functions and classes should be documented, including code snippets with example usage.

### 2.3 Function Documentation

When documenting individual functions, 4 things should be included:

  1. The name of the function,
  2. A short description of what the function does,
  3. The parameter names and descriptions,
  4. What the function returns.

These can be included using a markdown table for organization or an individual paragraph with a bolded heading of the function name.

Code snippets showing example usage are not required, but are nice to have if the function requires some specific set-up.

#### Example

**`pizza_order` module**

A small library that manages pizza orders.

| Function | Parameters | Return | Description |
|:---------|:-----------|:-------|:------------|
| `order_pizza` | `address` - `str` with user's address. <br/><br/> `size` - `str` with pizza size. <br/><br/> `toppings` - `list` of toppings. <br/><br/> `crust` - `str` with crust type. Defaults to `thin`. | `bool` if pizza was successfully ordered. | Takes the users order and address and orders a pizza. |

Usage:

```python
import pizza

ordered = pizza.order_pizza(
  address='130 Adelaide St W.',
  size=10,
  toppings=['cheese', 'pepperoni', 'onions', 'olives', 'olives']
)

print(ordered)
```

### 2.4 Class Documentation

For classes, each class should be under a bolded heading with the class name, followed by a short description of what the class is. Then, under the same heading, there should be 2 tables with information on the classes properties and methods.

For each class property, the row should have:

  1. The property name,
  2. The property type,
  3. A short description of what it is.

Class methods should include the same information as the [function documentation](#23-function-documentation).

Code snippets with example class instantiation and usage are helpful but not required.

#### Example

**Pizza Class**

Class `pizza` that bakes and delivers a pizza.

Properties:

| Property | Type | Description |
|:---------|:-----|:------------|
| `r`      | `int` | Pizza's size. |
| `slices` | `int` | Number of slices. |
| `crust`  | `str` | The type of crust on the pizza. |
| `toppings` | `list` | List of toppings on the pizza. |
| `baked`  | `bool` | Whether the pizza is baked. |

Methods:

| Method | Parameters | Return | Description |
|:-------|:-----------|:-------|:------------|
| `__init__` | `r` - `int` with pizza size. <br/><br/> `crust` - `str` with pizza size. <br/><br/> |  | Creates a new pizza. |
| `add_topping` | `*args` - `str` with new topping to add. | `list` of current toppings. | Adds a topping to the pizza. |
| `bake` | `time` - `int` with the duration to bake. |  | Sets the Pizza's `baked` property` `true.` |
| `deliver` | `address` - `str` with the address to deliver to. | `float` with cash received. | Delivers the pizza to the specified address if it has been baked. |

Usage:

```python
import pizza

p = pizza.pizza(r=12, crust='thin')

# Add extra olives.
p.add_topping('cheese', 'pepperoni', 'onions', 'olives', 'olives')
p.bake(15)
p.deliver('130 Adelaide St W.')
```

### 2.5 Database Documentation

For projects that include reading/writing from a database, it is usually helpful to include some information on the affected tables and where the database can be found. For each table used by the project, there should be a bolded heading with the table name followed by a short description of what the table holds and where it can be found (DB engine, host, port, DB name, etc).

A markdown table with the fields from the database table should also be included with the following:

  1. Field name,
  2. Field type.

If needed, additional information can be included with field descriptions, index information, or field linkage across tables. In the case where there are a large number of columns, or unknown fields in schema-less databases, only include the fields that are commonly searched or indexed.

#### Example

**Pizza Database**

The `pizza` database uses MongoDB to store the different types of pizzas and their toppings. The dbname is `pizza` and collection is `toppings`.

| Field | Type | Index | Description |
|:------|:-----|:------|:------------|
| `name` | `str` | ✓ | Name for the pizza. |
| `sku`  | `int` |   | Internal SKU for the pizza type. |
| `toppings` | `array` |  | List of toppings for making the pizza. |

Example Query:

```python
from pymongo import MongoClient

client = MongoClient()
pizza = client['pizza']['toppings'].find_one({'name': 'Hawaiian'})

for topping in pizza['toppings']:
  print(topping)
```
