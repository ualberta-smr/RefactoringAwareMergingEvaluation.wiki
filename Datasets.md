## IntelliMerge and RefactoringAwareMerging Datasets

First, unzip the `intelliMerge_data1.zip` file found in the the database folder ([here](https://github.com/ualberta-smr/RefactoringAwareMergingEvaluation/tree/master/database)). Then, create a database "intelliMerge_data1". 
Finally, use the command `mysql -u username -p intelliMerge_data1 < intelliMerge_data1.sql`.

Follow the same steps for the `refactoringAwareMerging.zip` file within the database folder.

## RefactoringAwareMerging Results Dataset (RQ1)

The RefactoringAwareMerging Results dataset contains all of the data collected for RQ1. This contains information such as the number of conflicts reported by each tool, the number of refactorings detected, and the runtime. 

For the results dataset, follow the same steps as above for the `refactoringAwareMerging_results.zip` file. Use 
`stats/evaluation_data_plotter.py` to obtain the plots used in the paper "A Systematic Comparison of Two Refactoring-aware Merging Techniques" (http://arxiv.org/abs/2112.10370). 

Table `merge_commit` contains the commit hash for the merge, the left parent, and right parent commits.

Table `merge_results` contains the results for each merge tool in each merge scenario (conflicting files, conflict blocks, conflicting LOC, and runtime).

Table `conflict_block` contains the file path for each conflict block, how large the conflict block is, the start and end lines, as well as which merge tool reported it. 

Table `refactoring` contains the refactoring type and refactoring detail for each detected refactoring. 