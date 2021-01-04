Simple Guide


### Variable type
There are 3 types of variable in jawascript
| Type        | in latin    |  Description |
| ----------- | ----------- | ----------   |
| ꦮꦶꦭꦔꦤ꧀    |  wilangan    | Number, can be integer or floating point |
| ꦠꦸꦭꦶꦱꦤ꧀    |  tulisan    | String     |
| ꦏꦠꦿꦔꦤ꧀   |  katrangan   | Statement  |

Number literal has to be written with `꧇` surrounding the number, for example : `꧇꧑꧇` `꧇꧑꧒꧇` `꧇꧔꧓꧇` (1, 12, 42).\
String literal has to be written with `꧊` surrounding the string, for example : `꧊ꦲꦶꦏꦶꦠꦸꦭꦶꦱꦤ꧀꧊` (iki tulisan).\
Statement is special that is has to be in the form of `value1` `comparison type` `value2`, Statement will be discussed deeper on it's own chapter.

### Declaring a variable
To declare variable, use keywords `ꦲꦤ (ana)` or `ꦮꦺꦴꦤ꧀ꦠꦼꦤ꧀ (wonten)` followed by **variable name**, followed by `꧈ꦤꦶꦏꦸ (niku)` or `꧈ꦲꦶꦏꦸ (iku)` and then followed by **variable type**, and always end it with `꧉`
for example
| Example     | in latin    |  Description |
| ----------- | ----------- | ----------   |
| ꦲꦤꦲ꧈ꦲꦶꦏꦸꦮꦶꦭꦔꦤ꧀꧉   |  `ana ꦲ, iku wilangan.`   | Declaring variable `ꦲ` as number |
| ꦮꦺꦴꦤ꧀ꦠꦼꦤ꧀ꦩ꧈ꦤꦶꦏꦸꦠꦸꦭꦶꦱꦤ꧀꧉  |  `wonten ꦩ, niku tulisan.` | Declaring variable `ꦩ` as string  |
| ꦲꦤꦒ꧈ꦤꦶꦏꦸꦏꦠꦿꦔꦤ꧀꧉   |  `ana ꦒ, niku katrangan.`  | Declaring variable `ꦒ` as statement |

you can freely interchange between `ꦲꦤ (ana)` and `ꦮꦺꦴꦤ꧀ꦠꦼꦤ꧀ (wonten)`, also `ꦤꦶꦏꦸ (niku)` and `ꦲꦶꦏꦸ (iku)`.\
Notice that in some cases, the letter merge, as in `ꦮꦺꦴꦤ꧀ꦠꦼꦤ꧀ꦩ` the `ꦩ` is merged with `ꦤ꧀` because the rule of aksara jawa where `ꦤ꧀ + ꦩ -> ꦤ꧀ꦩ`. In this case, the variable name will still be recognized as `ꦩ`. To help with this, you can use `꧌` and `꧍` as in `ꦮꦺꦴꦤ꧀ꦠꦼꦤ꧀꧌ꦲ꧍`so that the letter won't merge. But remember, in that cases, the variable will be recognized as `꧌ꦲ꧍` and is different from `ꦲ`.

### Initializing a variable and setting a value
To initialize variable or set a value to a variable, use keyword `ꦒꦤ꧀ꦠꦶ (ganti)` or `ꦒꦤ꧀ꦠꦺꦴꦱ꧀ (gantos)`, followed by **variable name**, followed by `ꦢꦢꦶ (dadi)`, followed by the *value* to assign. For example : 
| Example     | in latin    |  Description |
| ----------- | ----------- | ----------   |
| ꦒꦤ꧀ꦠꦶꦲꦢꦢꦶ꧇꧒꧇꧉   |  `ganti ꦲ dadi 2`   | Setting value 2 to variable `ꦲ` (where `ꦲ` is a number variable) |
| ꦒꦤ꧀ꦠꦶꦩꦢꦢꦶ꧊ꦲꦶꦏꦶꦠꦸꦭꦶꦱꦤ꧀꧊꧉  |  `ganti ꦩ dadi "iki tulisan"` | Setting value "iki tulisan" to variable `ꦩ` (string)  |
| ꦒꦤ꧀ꦠꦶꦒꦢꦢꦶꦲꦭꦸꦮꦶꦃꦱꦏ꧇꧒꧇꧉   |  `ganti ꦒ dadi ꦲ luwih saka 2`  | Setting a statement "`ꦲ` is greater than 2" to `ꦒ` (statement) |

Initialization and value setting done this way must be done with literals, for example, `ꦒꦤ꧀ꦠꦶ꧌ꦲ꧍ꦢꦢꦶ꧌ꦤ꧍꧉ (ganti ꧌ꦲ꧍ dadi ꧌ꦤ꧍)` is not a valid statement to copy the value from `꧌ꦤ꧍` to `꧌ꦲ꧍`, value copying can be done using variable operator.

### Statement
Statement variable has value in the form of `value1` `comparison type` `value2`. A value could be either a literal or a variable name. The comparison types that are available are : 

| Comparison Type | in latin    | Description      | 
| --------------- | ----------- | ---------------- |
| ꦭꦸꦮꦶꦃꦱꦏ       | luwih saka   | `>` greater than |
| ꦏꦸꦫꦁꦱꦏ        | kurang saka | `<` less than    |
| ꦥꦝꦏꦫꦺꦴ       | padha karo  | `=` equal to     |
| ꦲꦺꦴꦫ          | ora         | `¬` not          |

for example, when variable `ꦒ` is set to the statement "`ꦲ` is greater than 2", it'll evaluate to either `true` or `false` depending on the value of `ꦲ`. String comparison are also possible.\
Out of 4 comparison types that are available, `ꦲꦺꦴꦫ (ora)` is a bit different that it only accept one argument. So let's say we have a statement variable `ꦥ (pa)` and we wan't to negate it with variable `ꦝ (dha)` i.e. `ꦝ := ¬ꦥ`, we can set `ꦝ` with `ꦒꦤ꧀ꦠꦶꦝꦢꦢꦶꦲꦺꦴꦫꦥ꧉` `(ganti ꦝ dadi ora ꦥ)`.

### Variable Operation
