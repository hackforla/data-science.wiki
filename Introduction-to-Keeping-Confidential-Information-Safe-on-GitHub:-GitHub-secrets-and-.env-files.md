## Introduction

About to share your Jupyter Notebook/ Python script on GitHub? Hold up before you press that button!

If your script __does not__ contain confidential information such as keys, tokens, your username, etc., go ahead and share your awesome work! __However__, if you do indeed have confidential information in your script, there are a few extra steps you should take to keep your information safe.

The 2 main methods I will share below are 1) GitHub Secrets and 2) using .env files. 

_Note: There may be other ways to do the same thing. These are just what I used when completing my Hack for LA project. Feel free to do your own research online!_

## GitHub Secrets - Use when Python script is used in GitHub Actions

How GitHub Secrets works is similar to adding a value to a variable. Once you assign a value to a variable using GitHub Secrets, no one will be able to see what the value of the variable is, even if they have access to the repository. From there, you can refer to the variable in your Python script to use the value you assigned. See below to get a better idea of how it works and how to set it up.

### Prerequisites
If the repository you are uploading your files to is not created by you, you may have to get additional permissions to access and edit settings.

### Adding credentials in GitHub repository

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

### How to use your GitHub Secrets in Python scripts and GitHub Actions

1. Import os library with `import os` in Python script.

2. In a .yaml file, assign the secret to a name. See example below:
![image](https://github.com/hackforla/data-science/assets/76601090/4aff14b6-f1c2-4920-a395-2d79d1d241ad)

3. In your Python script, create a variable, referencing the names you assigned to your secret variables as the value. For example, if my GitHub Secret variable name is `API_KEY_GITHUB_PROJECTBOARD_DASHBOARD` and I named it the same in my .yaml file, and the variable I want to use to refer the value contained within the secret variable is named `GitHub_token`,
below is how I would create my`GitHub_token` variable: 

`GitHub_token = os.environ["API_KEY_GITHUB_PROJECTBOARD_DASHBOARD"]`

In this case, I can now use my confidential API key without worrying about anyone finding out by using the 'GitHub_token' variable throughout my Python script where appropriate. 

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

### What is it and how to create it

.env files are basically text files that contain 


### How to use .env files with Jupyter Notebooks



