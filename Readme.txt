(Main)

$ mkdir Lorenzo_IT120_Act1
$ cd Lorenzo_IT120_Act1
$ git init
$ touch Profile.txt
$ touch Education.txt
$ touch Background.txt
$ touch Readme.txt
$ touch Test.py
$ git add .
$ git status
$ git commit -m "Add required files"
$ git status
$ git add .
$ git status
$ git commit -m "Update all the files with required amends"
$ git status
$ git branch Lorenzo_B1
$ git branch Lorenzo_B2
$ git branch Lorenzo_B3
$ git branch Lorenzo_B4
$ git branch
$ git status
$ git add .
$ git commit -m "Update all the files with required amends"
$ git checkout Lorenzo_B1

(Branch 1)
$ git status
$ git add --all
$ git status
$ git commit -m "Add amends in the Profile.txt and update the Readme.txt"
$ git status
$ git checkout Lorenzo_B2

(Branch 2)

$ git status
$ git add --all
$ git status
$ git commit -m "Add amends in the Education.txt and update the Readme.txt"
$ git status
$ git checkout Lorenzo_B3

(Branch 3)

$ git status
$ git rm Test.py
$ git status
$ git add --all
$ git status
$ git commit -m "Add amends in the Background.txt, update Readme.txt, and remove Test.py"

(Branch 4)

$ git rm Test.py
$ git status
$ git add --all
$ git status
$ git commit -m "Update Readme.txt and remove Test.py"
$ git show Lorenzo_B1:Readme.txt > Readme_B1.txt
$ git show Lorenzo_B2:Readme.txt > Readme_B2.txt
$ git show Lorenzo_B3:Readme.txt > Readme_B3.txt
$ git type Readme_B1.txt >> Readme.txt
$ git type Readme_B2.txt >> Readme.txt
$ git type Readme_B3.txt >> Readme.txt
$ git add Readme.txt
$ git commit -m "Combined Readme.txt from Lorenzo_B1, Lorenzo_B2, and Lorenzo_B3 into Lorenzo_B4"






