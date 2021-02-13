Models are a simple way to structure your scrapped data before saving them to a file. The Model class is built around Panda's excellent DataFrame class.

## Creating a custom Model

In order to create a model, subclass the Model object from `zineb.models.Model` and then add fields to it. For example:

```
from zineb.models.datastructure import Model
from zineb.models.fields import CharField

class Player(Model):
    name = CharField()
```

### Using the custom model

On its own, a model does nothing. In order to make it work, you have to add values to it and then resolve the fields.

You can add values in multiple ways. The first, and easiest way to add values is through the `add_value` method:

```
player.add_value('name', 'Kendall Jenner')
```

Once a value is added to the field, a series of checks and validations are run on the value.

### Fields

Fields are a very simple way to passing HTML data to your model in a very structured way. Zineb comes with number of preset fields that you can use out of the box:

- CharField
- UrlField
- ImageField
- TextField
- DateField
- AgeField
- Function
- SmartField
  You an also create a custom field by suclassing the `Field` class. When doing so, your custom field has to provide a `resolve` function in order to determine how the value coming to that field should be treated.

#### Checks

Checks make sure that the value that was passed respects the constraints that were implemented as a keyword arguments on the field class. There are five basic checks:

- Maximum length
- Uniqueness
- Nullity
- Defaultness
- Validity (validators)

The maximum length check ensures that the value does not exceed a certain length.

The nullity check makes sure that the value is not null and that if a default is provided, that null value be replaced by the latter.

The defaultness provides a default value for null or none existing ones.

And, finally, the validity checks are a set of extra validation checks that can be passed to ensure value correctness.

For instance, suppose you want only values that do not exceed a certain length:

```
name = CharField(max_length=50)
```

Or suppose you want a default value for fields that are empty or blank:

```
name = CharField(default='Kylie Jenner')
```

#### Validators

__Validators__ validate the value itself. For instance, making sure that an URL is indeed an url or that an email follows the expected pattern that you would expect from an email.

Suppose you want only values that would be `Kendall Jenner`:

```
def check_name(value):
    if value == "Kylie Jenner":
        return None
    return value

name = CharField(validators=[check_name])
```


Zineb comes with a default set of validators. But you can also create yours and pass it to the field:

```
from zineb.models.datastructure import Model
from models.fields import CharField

def custom_validator(value):
    if value == 'Kendall Jenner':
        return 'Kylie Jenner'
    return value

class Player(Model):
    name = CharField(validators=[custom_validator])
```

You can also create validators that match a specific regex pattern using the `regex_compiler` decorator:

```
from zineb.models.datastructure import Model
from zineb.models.fields import CharField
from zineb.models.validators import regex_compiler

@regex_compiler(r'\d+')
def custom_validator(value):
    if value > 10:
        return value
    return 0

class Player(Model):
    age = IntegerField(validators=[custom_validator])
```

It is important to understand that the result of the regex compiler is reinjected into your custom validator on which you can then do various other checks.

#### Field resolution

Once the field tries to resolve the value, it will run __checks__ if any and will __validate__ the value before storing it.

In order to get the complete structured data, you need to call `resolve_values`:

```
player.add_value("name", "Kendall Jenner")
player.resolve_values()

    -> pandas.DataFrame
```

This returns a DataFrame object.

You can also call the `save` method to create a JSON file:

```
player.save(commit=True)

    -> JSON File
```