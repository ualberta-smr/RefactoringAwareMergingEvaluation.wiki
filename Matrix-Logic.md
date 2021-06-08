# Rename Method/Rename Method

## Conflict Logic

**Naming Conflict:**

* If the original names are the same and the new names differ, and they are in the same class, then there is a naming conflict.
* If the original names are different and the new names are the same, and they exist in the same class, then there is a naming conflict.

**Accidental Overload Conflict:**

* If the original names are different and the signatures are different, and the new names are the same, then there is accidental overloading.

**Accidental Override Conflict:**

* If a method does not override another method before the refactoring and the names are the same after the refactoring, and their classes are a super/sub class of each other, then this is an accidental override.

# Rename Class/Rename Method

## Dependence Logic

* If the original class of the renamed method is the same class as the class being renamed, then there is an ordering dependence. In other words, if className(m1) = className(c1).

## Simplification Logic

**Transitivity**

* If the renamed method of one refactoring is the same as the original method of another, then these are transitive refactoring operations.

# Rename Class/Rename Class

## Conflict Logic

**Naming Conflict:** 

* If the original class names are the same and the new class names differ, and a package contains both of them, then there is a naming conflict.
* If the original class names are different and the new class names are the same, and a package contains both of them, then there is a naming conflict.



# Extract Method/Rename Method

## Conflict Logic

**Naming Conflict:**

* If the renamed method and extracted method are in the same class and have the same signature then there is a naming conflict. 

**Accidental Overload Conflict:**

* If the renamed method and extracted method are in the same class and have the same name but have different signatures then there is accidental overloading. 

* If the renamed method and extracted method are in classes that inherit each other and the methods have the same name but different signatures, then there is an accidental inheritance overload conflict. 

**Accidental Override Conflict:**

* If the renamed method and extracted method are in classes that inherit each other and the methods have the same signature, then there is an accidental override conflict.
 
## Dependence Logic

* If the original method has the same signature as the source method and they exist in the same class, then there is ordering dependence. 

## Simplification Logic

**Combination**

* If the extract method refactoring's source method is the renamed method, we should update the source method's details to contain the original method in the rename method refactoring's information.

**Transitivity** 

* If the extracted method is the method that got renamed, then this is a transitive refactoring.

# Extract Method/Rename Class

## Dependence Logic

* If the class of the source method is the same as the class being renamed, then there is ordering dependence.

* If the class of the extracted method is the same as the class being renamed, then there is ordering dependence. 

## Simplification Logic

**Combination**

* If the extract method happens after the rename class, update the source method's class to the original class name.

* If the extract method happens before the rename class, update the extracted method's class to the renamed class name. 

# Extract Method/Extract Method

## Conflict Logic

**Naming Conflict:**

* If the extracted methods are in the same class and have the same signature, then there is a naming conflict. 

**Accidental Overload Conflict:**

* If the extracted Methods are in the same class and have the same name but have different signatures, then there is an accidental overload conflict.

* If the extracted methods have the same name and are in different classes that have an inheritance relation but have different signatures, then there is an accidental inheritance overload conflict. 

**Accidental Override Conflict:**

* If the extracted methods are in different classes and have the same signature, then there is an accidental override conflict. 

**Overlapping Fragments Conflict:**

* If the extract method refactorings have the same source method, we need to check for overlapping code fragments. If any code fragment in one extracted method equals a code fragment in the other, then there are overlapping code fragments and performing both refactorings will result in a conflict. 
