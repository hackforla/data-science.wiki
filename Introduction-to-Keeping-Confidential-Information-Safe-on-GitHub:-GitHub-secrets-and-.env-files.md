## Introduction

About to share your Jupyter Notebook/ Python script on GitHub? Hold up before you press that button!

If your script __does not__ contain confidential information such as keys, tokens, your username, etc., go ahead and share your awesome work! __However__, if you do indeed have confidential information in your script, there are a few extra steps you should take to keep your information safe.

The 2 main methods I will share below are 1) GitHub Secrets and 2) using .env files. 

_Note: There may be other ways to do the same thing. These are just what I used when completing my Hack for LA project. Feel free to do your own research online!_

## GitHub Secrets 

How GitHub Secrets works is similar to adding a value to a variable. Once you assign a value to a variable using GitHub Secrets, no one will be able to see what the value of the variable is, even if they have access to the repository. From there, you can refer to the variable in your Python script to use the value you assigned. See below to get a better idea of how it works and how to set it up.

### Prerequisites
If the repository you are uploading your files to is not created by you, you may have to get additional permissions to access and edit settings.

### Adding credentials 

1) Ensure that the menu option "Settings" is available to you when you are in the repository:
<img width="672" alt="image" src="https://github.com/hackforla/data-science/assets/76601090/a5c6f48b-0d46-466d-8864-778f7e1f548a">

2) Click "Settings" and scroll down until you see the option "Secrets and variables" under "Security" in the left menu:
<img width="253" alt="image" src="https://github.com/hackforla/data-science/assets/76601090/ba5a8d03-13a0-49cc-9fa8-62258a912310">

#### How to add JSON keys to GitHub secrets - `base64` library

### How to use in Python scripts


## .env Files

### What is it and how to create it


### How to use .env files with Jupyter Notebooks



