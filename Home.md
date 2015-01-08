Welcome to the sweep wiki!

Sweep is a ruby written program to build a password dictionary for use with pentesting password cracking tools.

It is specifically designed to be used following an amount of social engineering research on your intended target. Most people still use fairly easy to guess words in their passwords – their children’s names, favourite team etc. Sweep takes these words and creates new variations and combinations of this word to create a targeted password list. It will:

•	Take up to three strings of text per run (program can be run multiple time to keep building on word list)
•	Add upper case characters
•	Add special characters
•	Replace letters with special characters (e.g. s with $)
•	Replace letters with numbers (e.g. o with 0)
•	Add common number formats at beginning and end of password
•	Add dates at beginning and end of password (UK ddmm format, American mmdd format or both)
•	Reverse passwords
•	Where multiple strings entered, create various combinations. E.g. word1andword2, word1_word2, word1 word 2 etc.)
•	Create passwords of a minimum length (e.g. Facebook passwords are min 8 chars).

Sweep requires ruby to be installed on your server.

