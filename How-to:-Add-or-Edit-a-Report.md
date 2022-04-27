Reports can be used for blog posts, project reports, and general updates.

# Overview
> `LAVISEHA.github.io` is based off the Jekyll Serif Theme. In these theme, reports are called `services`. Therefore, in this website, whenever you see something called a `service` know that it is related to a report. 

### Where are reports displayed?
Reports are listed in the main landing page of the website. It is also possible to find them by clicking "Reports" in the top menu.

# The "Reports" list page:
As shown in this screenshot of the original theme:
<img width="1439" alt="image" src="https://user-images.githubusercontent.com/7307817/165522366-09f234e0-e8a8-441c-9051-2b8adf5a60a8.png">

When you click on the "Reports" menu item, you are directed to a list of reports. There is some content above this list of reports. 

To edit this content:

1. Go to the [Github repository](https://github.com/LAVISEHA/LAVISEHA.github.io).

2. Open the `services.md` file. Here is the [link to .services.md](https://github.com/LAVISEHA/LAVISEHA.github.io/blob/bh-pages/services.md)

3. Click on the pencil to start editing. <img width="358" alt="image" src="https://user-images.githubusercontent.com/7307817/165524990-b89a1ff5-3cd2-4508-9964-a529e9adefed.png">. 

4. To change the image, change the url of `intro_image`.

<img width="369" alt="image" src="https://user-images.githubusercontent.com/7307817/165525155-3cf6a145-0def-497e-a332-4253392ef0ba.png">

5. To change the other content, change the main body of the file.

<img width="708" alt="image" src="https://user-images.githubusercontent.com/7307817/165525332-7cc1191b-85ab-4ae7-b353-86f7a64a155e.png">

4. To save your changes and push them to the website:
    1. Scroll to the bottom of the file.
    2. Add a descriptive commit message to let others know what you are changing. For example: "I updated the image to the group portrait"
    3. Click `Commit` to save your changes.

<img width="739" alt="image" src="https://user-images.githubusercontent.com/7307817/165531646-e88c7ba3-dbff-43df-b479-38f3570168ee.png">


# Editing or Adding a Blog:
## Where is the content for blogs located in Github? 

All blogs are located in the following folder (also called a directory):
1. Go to the [Github repository](https://github.com/LAVISEHA/LAVISEHA.github.io).

2. Open the `_services` directory by clicking on it, or follow this [direct link to the `_services` folder](https://github.com/LAVISEHA/LAVISEHA.github.io/tree/bh-pages/_services). 


Each of the `.md` files in this folder represents a different "blog". 

## To edit an existing blog:
1. In the `_services` directory, open the `.md` file you want to change. For example, click on: `accounting.md`.

2. Click on the pencil to start editing. <img width="358" alt="image" src="https://user-images.githubusercontent.com/7307817/165524990-b89a1ff5-3cd2-4508-9964-a529e9adefed.png">. 

3. To change the title shown on the `Reports` list, change the `title`

<img width="375" alt="image" src="https://user-images.githubusercontent.com/7307817/165533862-b183f5a7-8651-489e-a95c-67971f598062.png">

4. To change the other content, change the main body of the file.

5. To save your changes and push them to the website:
    1. Scroll to the bottom of the file.
    2. Add a descriptive commit message to let others know what you are changing. For example: "I updated the image to the group portrait"
    3. Click `Commit` to save your changes.

<img width="739" alt="image" src="https://user-images.githubusercontent.com/7307817/165531646-e88c7ba3-dbff-43df-b479-38f3570168ee.png">

## To add a new blog:
1. In the `_services` directory, Click `Add file` and then click `Create new file`.
 
<img width="331" alt="image" src="https://user-images.githubusercontent.com/7307817/165534580-28a2f4fb-9e4f-45ba-9ffc-e3886083cf5d.png">

2. Name your file. File names should be all lowercase, contain no spaces, and end with `.md` For example: 
    
<img width="695" alt="image" src="https://user-images.githubusercontent.com/7307817/165537702-874c933e-012d-408f-839d-502265c62acc.png">

> GOOD: `mapping.md`
> BAD: `Mapping`
>
> GOOD: `mapping_in_mwanza.md`
> BAD: `Mapping in Mwanza.md` 

3. Copy and paste the following into the main content of the file. Be sure to fill in all of the information.

```
---
title: "MY TITLE"
date: 2018-11-18T12:33:46+10:00
featured: true
weight: 1
---

YOUR CONTENT!!
```

<img width="695" alt="image" src="https://user-images.githubusercontent.com/7307817/165537874-2bb0e2fa-cc6a-40ae-87c5-9e8d5c859c9a.png">

4. Replace MY TITLE with the title of your new report. Make sure it is still surrounded by "" marks.

> GOOD: `title: "Planted 500 trees"`
> BAD: `title: Planted 500 trees`

5. Replace the date with today's date. For example `2018-11-18T12:33:46+10:00` becomes `2022-04-27T12:33:46+10:00`.

6. Replace `YOUR CONTENT!!` with the text of your report.

7. To save your changes and push them to the website:
    1. Scroll to the bottom of the file.
    2. Add a descriptive commit message to let others know what you are changing. For example: "I added a report about our project with OMDTZ"
    3. Click `Commit` to save your changes.

<img width="739" alt="image" src="https://user-images.githubusercontent.com/7307817/165531646-e88c7ba3-dbff-43df-b479-38f3570168ee.png">




