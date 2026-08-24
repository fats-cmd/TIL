### Today I Learned

A running log of small tips, tricks, and fixes I discover daily. 

### 2026-08-20

### Git: Undo the Most Recent Commit Locally

If you accidentally commit code to the wrong branch, you can undo it while keeping your changes staged. 

bash

git reset --soft HEAD~1

Use code with caution.

* **Tags:** #git #cli

### Python: Clean Dictionary Merging (Python 3.9+)

Instead of using .update(), you can use the merge operator (|) to combine two dictionaries into a new one. 

python

dict_a = {'a': 1}
dict_b = {'b': 2}
merged = dict_a | dict_b  # {'a': 1, 'b': 2}

Use code with caution.

* **Tags:** #python #coding

### 08-24-2026

### Linux: Change password on ubuntu 

Well i've known that changing passwords on a linux machine was no big deal. 
but now, i can actually do it. you first of all restart your computer then hit the esc or shift key(hold the shift key) then it takes you the GRUN/GRUB menu select advance --> recovery mode --> root. 
When inside root you unmount the file system, make it writable then change your password using the **passwd** program. 
[mount -o remount,rw /]
[ls /home]
[passwd <result of ls /home>]

* **Tags:** #linux, #bash #ubuntu, #programming
