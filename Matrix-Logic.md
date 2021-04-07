# Naming Conflict Logic

## Method Rename/Method Rename 

* If the original names are the same and the new names differ, and they are in the same class, then there is a naming conflict.
* If the original names are different and the new names are the same, and they exist in the same class, then there is a naming conflict.
* If the original names are different and the signatures are different, and the new names are the same, then there is accidental overloading.

## Class Rename/Class Rename

* If the original class names are the same and the new class names differ, and a package contains both of them, then there is a naming conflict.
* If the original class names are different and the new class names are the same, and a package contains both of them, then there is a naming conflict.

# Inheritance Conflict Logic

## Method Rename/Method Rename

* If a method does not override another method before the refactoring and the names are the same after the refactoring, and their classes are a super/sub class of each other, then this is an accidental override.

# Dependence Logic

## Rename Class/Rename Method

* If the original class of the renamed method is the same class as the class being renamed, then there is an ordering dependence. In other words, if className(m1) = className(c1).

## Extract Method/Rename Class

* If the class of the source method is the same as the class being renamed, then there is ordering dependence.

* If the class of the extracted method is the same as the class being renamed, then there is ordering dependence. 