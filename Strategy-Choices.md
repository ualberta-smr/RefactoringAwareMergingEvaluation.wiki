# Summary

We are compiling the strategies we are using in this page so we can keep track of the pros and cons for each one. 

# Fine-grained Vs. Coarse-grained

## Fine-grained

We are currently using the fine-grained approach of looking at refactoring operations in each commit between the base and parent commit. 

**Pros:**

* We are able to consider refactoring operations that might not be detected in a coarse-grained approach

**Cons:**

* We need to preserve the ordering of refactoring operations through the commit history

# Dispatch

## Double Dispatch with Visitor Pattern

We are using double dispatch to determine which logic cell in the matrix to use for checking for a refactoring conflict. We emulate it in Java using the visitor pattern.

**Pros:**

* It is scalable and maintainable. 

* It is easy to read.

**Cons:**

* It is hard to understand. 



# Git Merge

## Commit Refactoring Changes

We are currently committing the refactoring changes for each branch and merging those changes. We undo the left branch commits, add the changes, and commit the changes. We repeat the same steps for the right branch. We currently use "RefMerge" as the commit message for each commit so the user knows that the commits are not part of their history. 

**Pros:**

* We do not need to save copies of the left, right, and base versions to different folders.

* We can use the IntelliJ Git API.

* We use actual Git merge.

**Cons:**

* We cannot change the Git merge algorithm.

## Git merge-file

We could use git merge-file to merge each file individually. We would need a version of the file in the left commit, right commit, and base commit. 

**Pros:**

* We do not need to create a commit on each branch

**Cons:**

* We need to copy the left version, right version, and base version to temporary directories. 

* We cannot change the algorithm in merge-file.