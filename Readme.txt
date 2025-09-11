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






commit f9a6380e676eb203655d585ba246c46ba03b7606
Author: captaincarol089-cmyk <captaincarol09@gmail.com>
Date:   Thu Sep 11 06:54:31 2025 +0800

    Update the Background.txt

diff --git a/Background.txt b/Background.txt
index 2506778..c02fb22 100644
--- a/Background.txt
+++ b/Background.txt
@@ -1,3 +1 @@
 Language: Bisaya, Tagalog
-Person to be contacted: Nenita G. Lorenzo
-Address: Purok 5 A Dahican, Caloc-an, Magallanes, Agusan del Norte
\ No newline at end of file
