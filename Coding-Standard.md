# Coding Standards: (PHP)

## Naming Conventions:

### Variable Name:
All variable names in PHP start with a dollar sign ($), followed by the name of the variable. Variable name should in lower case. For multiple word variable the should in “lower_case_with_underscores”. Variable names are case-sensitive ($myVar and $myvar are considered different variables).
They can only start with a letter (a-z, A-Z) or an underscore (“_”).

### Example:
$greeting = "Hello, world!";
$number = 42;
$isTrue = true;
$temperature = 25.5;
$colors = ["red", "green", "blue"];
$userInfo = [
    "username" => "john_doe",
    "email" => "john@example.com",
    "age" => 30
];

## Constants Name:
Constants are usually written in uppercase letters to distinguish them from variables. If our constant name consists of multiple words, we can use underscores (“_”)to separate them.
### Examples
'CONSTANT_NAME', 'constant_value'

## Method Name:
Use descriptive names that indicate the purpose of the method/function. The name should explain what the method does. Method names can contain letters (a-z, A-Z), numbers (0-9), and underscores (“_”). Avoid using special characters or spaces. Typically, method names should start with a verb to indicate that an action is being performed (e.g., calculateTotal(), getUserInfo()).

### Example:
public function methodName($parameter1, $parameter2)

## Package and Module Names:
In PHP, there is no strict built-in concept of "packages" or "modules" like in some other programming languages.

## Class Name:
Class names in PHP typically follow the PascalCase convention, also known as "StudlyCaps." This means that each word in the class name starts with an uppercase letter, and there are no spaces or underscores between words.

### Example:
class ClassName {
    // Class members and methods
}

## Exception Names:
The name of your custom exception class should reflect the type of error or exceptional situation it represents. Exception class names should use the PascalCase convention.

### Example:
class InvalidInputException extends \Exception {
    // Exception implementation
}

## Indentation:
The widely accepted standard for PHP indentation is to use 4 spaces.

### Example:
    public function exampleMethod()
    {
        if ($condition) {
            // Indentation level 1 (4 spaces)
            if ($anotherCondition) {
                // Indentation level 2 (8 spaces)
            }
        }
    }

