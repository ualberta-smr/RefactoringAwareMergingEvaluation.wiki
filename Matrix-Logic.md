# Naming Conflict Logic

## Method Rename 

* If the original names are the same and the new names differ, and they are in the same class, then there is a naming conflict.
* If the original names are different and the new names are the same, and they exist in the same class, then there is a naming conflict.
* If the original names are the same and the signatures are different, and the new names are different, then they are originally overloaded. This is a naming conflict for overloaded methods.

## Class Rename

* If the original class names are the same and the new class names differ, and a package contains both of them, then there is a naming conflict.
* If the original class names are different and the new class names are the same, and a package contains both of them, then there is a naming conflict.

# Inheritance Conflict Logic

## Method Rename

* If a method overrides another method before the refactoring and the names are different after the refactoring, then there is an accidental override removal.
* If a method does not override another method before the refactoring and the names are the same after the refactoring, and their classes are a super/sub class of each other, then this is an accidental override.


## Class Rename <- This might not be something we need to check.

* If a class is a sub/super class of another before the refactoring, and their names are the same before the refactoring, but their names are different after the refactoring, then this creates an inheritance conflict.
* If a class is not a sub/super class of another class before the refactoring and their names are the same after the refactoring, and they are a sub/super class after the refactoring, this is an inheritance conflict.