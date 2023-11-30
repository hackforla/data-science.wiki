## Introduction

About to share your Jupyter Notebook/ Python script on GitHub? Hold up before you press that button!

If your script __does not__ contain confidential information such as keys, tokens, your username, etc., go ahead and share your awesome work! __However__, if you do indeed have confidential information in your script, there are a few extra steps you should take to keep your information safe.

The 2 main methods I will share below are 1) GitHub Secrets and 2) using .env files. 

_Note: There may be other ways to do the same thing. These are just what I used when completing my Hack for LA project. Feel free to do your own research online!_

## GitHub Secrets - Use when Python script is used in GitHub Actions Workflows

How GitHub Secrets works is similar to adding a value to a variable. Once you assign a value to a variable using GitHub Secrets, no one will be able to see what the value of the variable is, even if they have access to the repository. From there, you can refer to the variable in your Python script to use the value you assigned. See below to get a better idea of how it works and how to set it up.

### Prerequisites
If the repository you are uploading your files to is not created by you, you may have to get additional permissions to access and edit settings.

### Part 1: Adding credentials in GitHub repository

1. Ensure that the menu option "Settings" is available to you when you are in the repository:

<img width="600" src="https://github.com/hackforla/data-science/assets/76601090/a5c6f48b-0d46-466d-8864-778f7e1f548a">

2. Click "Settings" and scroll down until you see the option "Secrets and variables" under "Security" in the left menu:

<img src = "https://github.com/hackforla/data-science/assets/76601090/869f1bf5-0269-470c-8e0f-48c29f22d4cb" width = "253" height = "400">

3. Click the dropdown option for "Secrets and variables" and click "Actions"
<img src="https://github.com/hackforla/data-science/assets/76601090/b9e1780b-ad37-4981-8fe7-df730f43131a" width = "253" height = "200">

4. Click the green button "New repository secret" to add a variable (Name) and value (Secret):

<img src = "https://github.com/hackforla/data-science/assets/76601090/37c589e1-b31e-41e9-a05c-75b7f02df0fd" width = "650" height = "490">

<img src = "https://github.com/hackforla/data-science/assets/76601090/89864ea5-f7cf-4f8b-b423-24973ab10ed7" width = "600" height = "300">

5. Voila! Your newly created variable should now appear under "Repository Secrets"

***

FYI, here are the rules GitHub has for secret names ([See source for more information](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions))
- Names can only contain alphanumeric characters ([a-z], [A-Z], [0-9]) or underscores (_). Spaces are not allowed.
- Names must not start with the GITHUB_ prefix.
- Names must not start with a number.
- Names are case insensitive.
- Names must be unique at the level they are created at.

***

### Part 2: How to use your GitHub Secrets in Python scripts and GitHub Actions

1. In a .yaml file (creates workflow), assign the secret to a name. See example below:
![image](https://github.com/hackforla/data-science/assets/76601090/4aff14b6-f1c2-4920-a395-2d79d1d241ad)

"GitHub Actions can only read a secret if you explicitly include the secret in a workflow." (Source: [GitHub Secrets Documentation for more information](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions))

2. Import os library with `import os` in Python script.

3. In your Python script, create a variable and assign your secret value by referencing the names you assigned to your secret variables in the .yaml file. For example, if my GitHub Secret variable name is `API_KEY_GITHUB_PROJECTBOARD_DASHBOARD` and I named it the same in my .yaml file, and the variable I want to use to call the value contained within the secret variable is named `GitHub_token`,
below is how I would create my `GitHub_token` variable: 

`GitHub_token = os.environ["API_KEY_GITHUB_PROJECTBOARD_DASHBOARD"]`

In this case, I can now use my confidential API key without worrying about anyone finding out what it is by using the 'GitHub_token' variable throughout my Python script where appropriate. 

#### How to add JSON keys to GitHub Secrets - `base64` library

Sometimes, the confidential information that you want to add to GitHub Secrets may not just be a simple string or number. In my case, it was in a semi-structured format - JSON. To add the JSON key to GitHub Secrets, I had to first encode it into a string. This is how I went about it using the `base64` library:

1. Import `json` and `base64` libraries using:
`import json`
`import base64`

2. Open the JSON file using `variable_name = open('nameoffile.json')`

3. Access the content of the JSON file using `content = json.load(variable_name)`

4. At this point, the value stored in the `content` variable is in the form of a dictionary. 

5. Convert the dictionary into a string using `string = json.dumps(content)`

6. From here, execute the following to obtain your base64 encoded key:

`string_bytes = string.encode('ascii')`

`base64_bytes = base64.b64encode(string_bytes)`

`base64_key_string = base64_bytes.decode('ascii')`

7. Now you can output the value in `base64_key_string` and put it into GitHub Secrets.

If you need to reverse the base64 encoding to get the original content in the JSON file, you can do the following:

`base64_bytes = base64_key_string.encode('ascii')`

`string_bytes = base64.b64decode(base64_bytes)`

`string = string_bytes.decode('ascii')`

`json_content = json.loads(string)`

#### Resources

* [Encoding and Decoding using BAse64](https://www.python-engineer.com/posts/base64-module/)
* [Using JSON in your GitHub Actions when authenticating with GCP](https://medium.com/@verazabeida/using-json-in-your-github-actions-when-authenticating-with-gcp-856089db28cf)

## .env Files

Resources: 
- Purpose of .env files: [A Gentle Introduction to .env Files](https://blog.bitsrc.io/a-gentle-introduction-to-env-files-9ad424cc5ff4)

### What is it and how to create it

.env files are basically text files that contain your confidential information in a format similar to the one below:
![image](https://github.com/hackforla/data-science/assets/76601090/3429571f-1c9e-41df-8054-ff8670ce7acb)

See example .env file template I created for people to create their own .env files to run my Jupyter Notebook code:

![image](https://github.com/hackforla/data-science/assets/76601090/719fd92a-8756-47b3-b746-a76a978ad539)

As you might have gathered by now, .env files are created as a means to keep your sensitive information separate from your codebook. .env files are stored locally in your system, which you can access on your computer to run your Jupyter notebook/ .ipynb file smoothly by putting both files in the same location. By doing so, you can freely share your code with others without worrying about your confidential information being compromised. By giving people a template, users can create their own .env file to run with the notebook/.ipynb file you just shared with them. 

Now that you have a general idea on what .env files are for and what it looks like, let's get on with the steps to create such a file. 

There are 2 methods, one using "Notepad" and the other using "Visual Studio Code".

***
Notepad Method (Since I only have a Windows computer, steps below apply to Windows PC and laptops - general idea should be the same for Mac though):

1. Click ![image](https://github.com/hackforla/data-science/assets/76601090/329c2a3f-e8c4-4a23-9e68-06c379e4d35d) (Start button) and search for "Notepad"




### How to use .env files with Jupyter Notebooks

## Introduction

About to share your Jupyter Notebook/ Python script on GitHub? Hold up before you press that button!

If your script __does not__ contain confidential information such as keys, tokens, your username, etc., go ahead and share your awesome work! __However__, if you do indeed have confidential information in your script, there are a few extra steps you should take to keep your information safe.

The 2 main methods I will share below are 1) GitHub Secrets and 2) using .env files. 

_Note: There may be other ways to do the same thing. These are just what I used when completing my Hack for LA project. Feel free to do your own research online!_

## GitHub Secrets - Use when Python script is used in GitHub Actions Workflows

How GitHub Secrets works is similar to adding a value to a variable. Once you assign a value to a variable using GitHub Secrets, no one will be able to see what the value of the variable is, even if they have access to the repository. From there, you can refer to the variable in your Python script to use the value you assigned. See below to get a better idea of how it works and how to set it up.

### Prerequisites
If the repository you are uploading your files to is not created by you, you may have to get additional permissions to access and edit settings.

### Part 1: Adding credentials in GitHub repository

1. Ensure that the menu option "Settings" is available to you when you are in the repository:

<img width="600" src="https://github.com/hackforla/data-science/assets/76601090/a5c6f48b-0d46-466d-8864-778f7e1f548a">

2. Click "Settings" and scroll down until you see the option "Secrets and variables" under "Security" in the left menu:

<img src = "https://github.com/hackforla/data-science/assets/76601090/869f1bf5-0269-470c-8e0f-48c29f22d4cb" width = "253" height = "400">

3. Click the dropdown option for "Secrets and variables" and click "Actions"
<img src="https://github.com/hackforla/data-science/assets/76601090/b9e1780b-ad37-4981-8fe7-df730f43131a" width = "253" height = "200">

4. Click the green button "New repository secret" to add a variable (Name) and value (Secret):

<img src = "https://github.com/hackforla/data-science/assets/76601090/37c589e1-b31e-41e9-a05c-75b7f02df0fd" width = "650" height = "490">

<img src = "https://github.com/hackforla/data-science/assets/76601090/89864ea5-f7cf-4f8b-b423-24973ab10ed7" width = "600" height = "300">

5. Voila! Your newly created variable should now appear under "Repository Secrets"

***

FYI, here are the rules GitHub has for secret names ([See source for more information](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions))
- Names can only contain alphanumeric characters ([a-z], [A-Z], [0-9]) or underscores (_). Spaces are not allowed.
- Names must not start with the GITHUB_ prefix.
- Names must not start with a number.
- Names are case insensitive.
- Names must be unique at the level they are created at.

***

### Part 2: How to use your GitHub Secrets in Python scripts and GitHub Actions

1. In a .yaml file (creates workflow), assign the secret to a name. See example below:
![image](https://github.com/hackforla/data-science/assets/76601090/4aff14b6-f1c2-4920-a395-2d79d1d241ad)

"GitHub Actions can only read a secret if you explicitly include the secret in a workflow." (Source: [GitHub Secrets Documentation for more information](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions))

2. Import os library with `import os` in Python script.

3. In your Python script, create a variable and assign your secret value by referencing the names you assigned to your secret variables in the .yaml file. For example, if my GitHub Secret variable name is `API_KEY_GITHUB_PROJECTBOARD_DASHBOARD` and I named it the same in my .yaml file, and the variable I want to use to call the value contained within the secret variable is named `GitHub_token`,
below is how I would create my `GitHub_token` variable: 

`GitHub_token = os.environ["API_KEY_GITHUB_PROJECTBOARD_DASHBOARD"]`

In this case, I can now use my confidential API key without worrying about anyone finding out what it is by using the 'GitHub_token' variable throughout my Python script where appropriate. 

#### How to add JSON keys to GitHub Secrets - `base64` library

Sometimes, the confidential information that you want to add to GitHub Secrets may not just be a simple string or number. In my case, it was in a semi-structured format - JSON. To add the JSON key to GitHub Secrets, I had to first encode it into a string. This is how I went about it using the `base64` library:

1. Import `json` and `base64` libraries using:
`import json`
`import base64`

2. Open the JSON file using `variable_name = open('nameoffile.json')`

3. Access the content of the JSON file using `content = json.load(variable_name)`

4. At this point, the value stored in the `content` variable is in the form of a dictionary. 

5. Convert the dictionary into a string using `string = json.dumps(content)`

6. From here, execute the following to obtain your base64 encoded key:

`string_bytes = string.encode('ascii')`

`base64_bytes = base64.b64encode(string_bytes)`

`base64_key_string = base64_bytes.decode('ascii')`

7. Now you can output the value in `base64_key_string` and put it into GitHub Secrets.

If you need to reverse the base64 encoding to get the original content in the JSON file, you can do the following:

`base64_bytes = base64_key_string.encode('ascii')`

`string_bytes = base64.b64decode(base64_bytes)`

`string = string_bytes.decode('ascii')`

`json_content = json.loads(string)`

#### Resources

* [Encoding and Decoding using BAse64](https://www.python-engineer.com/posts/base64-module/)
* [Using JSON in your GitHub Actions when authenticating with GCP](https://medium.com/@verazabeida/using-json-in-your-github-actions-when-authenticating-with-gcp-856089db28cf)

## .env Files

Resources: 
- Purpose of .env files: [A Gentle Introduction to .env Files](https://blog.bitsrc.io/a-gentle-introduction-to-env-files-9ad424cc5ff4)

### What is it and how to create it

.env files are basically text files that contain your confidential information in a format similar to the one below:
![image](https://github.com/hackforla/data-science/assets/76601090/3429571f-1c9e-41df-8054-ff8670ce7acb)

See example .env file template I created for people to create their own .env files to run my Jupyter Notebook code:

![image](https://github.com/hackforla/data-science/assets/76601090/719fd92a-8756-47b3-b746-a76a978ad539)

As you might have gathered by now, .env files are created as a means to keep your sensitive information separate from your codebook. .env files are stored locally in your system, which you can access on your computer to run your Jupyter notebook/ .ipynb file smoothly by putting both files in the same location. By doing so, you can freely share your code with others without worrying about your confidential information being compromised. By giving people a template, users can create their own .env file to run with the notebook/.ipynb file you just shared with them. 

Now that you have a general idea on what .env files are for and what it looks like, let's get on with the steps to create such a file. 

There are 2 methods, one using "Notepad" and the other using "Visual Studio Code".

***
Notepad Method (Since I only have a Windows computer, steps below apply to Windows PC and laptops - general idea should be the same for Mac though):

1. Click ![image](https://github.com/hackforla/data-science/assets/76601090/329c2a3f-e8c4-4a23-9e68-06c379e4d35d) (Start button) and search for "Notepad"




### How to use .env files with Jupyter Notebooks
