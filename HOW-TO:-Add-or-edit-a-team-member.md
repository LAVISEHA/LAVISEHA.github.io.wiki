Team members can be seen by clicking on the `Team` Menu option.

# The "Team" list page:
As shown in this screenshot of the original theme:
<img width="966" alt="image" src="https://user-images.githubusercontent.com/7307817/165743076-023b8031-ca33-480d-a72c-86ee6c4ec4e8.png">

When you click on the "Team" menu item, you are directed to a list of teammates. There is some content above this list of reports. 

To edit this content:

1. Go to the [Github repository](https://github.com/LAVISEHA/LAVISEHA.github.io).

2. Open the `team.md` file. Here is the [link to .services.md](https://github.com/LAVISEHA/LAVISEHA.github.io/blob/bh-pages/team.md)

3. Click on the pencil to start editing. <img width="358" alt="image" src="https://user-images.githubusercontent.com/7307817/165524990-b89a1ff5-3cd2-4508-9964-a529e9adefed.png">. 

4. To change the content, change the main body of the file.
<img width="906" alt="image" src="https://user-images.githubusercontent.com/7307817/165743372-e721bb3b-8428-4336-a397-fc726cc4befa.png">

5. To save your changes and push them to the website:
    1. Scroll to the bottom of the file.
    2. Add a descriptive commit message to let others know what you are changing. For example: "I updated the image to the group portrait"
    3. Click `Commit` to save your changes.

<img width="739" alt="image" src="https://user-images.githubusercontent.com/7307817/165531646-e88c7ba3-dbff-43df-b479-38f3570168ee.png">



# Editing or Adding a Team mate:
## Where is the content for team members located in Github? 

1. Go to the [Github repository](https://github.com/LAVISEHA/LAVISEHA.github.io).

2. Open the `_team` directory by clicking on it, or follow this [direct link to `_team`](https://github.com/LAVISEHA/LAVISEHA.github.io/tree/bh-pages/_team). 


Each of the `.md` files in this folder represents a different team member. 

## To edit an existing teammate:
1. In the `_team` directory, open the `.md` file you want to change. For example, click on: `bill-mcdonald.md`.

2. Click on the pencil to start editing. <img width="358" alt="image" src="https://user-images.githubusercontent.com/7307817/165524990-b89a1ff5-3cd2-4508-9964-a529e9adefed.png">. 

3. Make any needed changes. See Adding a new Teammate.

5. To save your changes and push them to the website:
    1. Scroll to the bottom of the file.
    2. Add a descriptive commit message to let others know what you are changing. For example: "I updated the image to the group portrait"
    3. Click `Commit` to save your changes.

<img width="739" alt="image" src="https://user-images.githubusercontent.com/7307817/165531646-e88c7ba3-dbff-43df-b479-38f3570168ee.png">

## To add a new teammate:
1. In the `_team` directory, Click `Add file` and then click `Create new file`.
 
<img width="331" alt="image" src="https://user-images.githubusercontent.com/7307817/165534580-28a2f4fb-9e4f-45ba-9ffc-e3886083cf5d.png">

2. Name your file. File names should be all lowercase, contain no spaces, and end with `.md` For example: 
    
<img width="695" alt="image" src="https://user-images.githubusercontent.com/7307817/165537702-874c933e-012d-408f-839d-502265c62acc.png">

> GOOD: `kristen-tonga.md`
> BAD: `Kristen Tonga`
>
> GOOD: `kristen_tonga.md`
> BAD: `KRISTEN ToNgA.md` 

3. Copy and paste the following into the main content of the file. Be sure to fill in all of the information.

```
---
title: "PERSON NAME"
date: 2018-11-19T10:47:58+10:00
draft: false
image: "images/PICTURE_OF_TEAMMATE.jpg"
jobtitle: "JOB DESCRIPTION"
linkedinurl: ""
promoted: true
weight: 1
layout: team
---

DESCRIPTION OF PERSON!!
```

<img width="695" alt="image" src="https://user-images.githubusercontent.com/7307817/165537874-2bb0e2fa-cc6a-40ae-87c5-9e8d5c859c9a.png">

4. Replace PERSON NAME with the persons names. Make sure it is still surrounded by "" marks.

> GOOD: `title: "Kristen Tonga"`
> BAD: `title: Kristen Tonga`

5. Replace the date with today's date. For example `2018-11-18T12:33:46+10:00` becomes `2022-04-27T12:33:46+10:00`.

6. Add a picture of the teammate. Replace `image: "images/PICTURE_OF_TEAMMATE.jpg"` with the proper PICTURE_OF_TEAMMATE.jpg.

7. Add a job title. For example: `jobtitle: "Software Engineer"`.

6. Replace `DESCRIPTION OF PERSON!!` with more information about the person. For example: `Kristen Tonga is a software engineer, with many years of experience working on 3 continents, who specializes in mobile app development.`

7. To save your changes and push them to the website:
    1. Scroll to the bottom of the file.
    2. Add a descriptive commit message to let others know what you are changing. For example: "I added a report about our project with OMDTZ"
    3. Click `Commit` to save your changes.

<img width="739" alt="image" src="https://user-images.githubusercontent.com/7307817/165531646-e88c7ba3-dbff-43df-b479-38f3570168ee.png">




