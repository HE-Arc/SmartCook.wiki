![](https://i.imgur.com/pW7K0Xp.png)

<font size="4pt"><sup>*Autumn 2021*</sup></font>
###### tags: `Statement of work`

<font size="4pt"><strong>Project name : </strong>Smart Cook</font> 

# <font size="8pt"><b> Statement of work</b></font>

---
<font size="3pt">_**Authors :**_</font>
Simon Meier
Yasmine Margueron

## 1. Introduction

Application to manage what you have for aliments in your fridge and in which recipes you could use them. For example, if you have an onion and a tomato, you can search for recipes that contains only those ingredients, or all the recipes.

The goal here is to suggest recipes based of what the user has, and make it as simple and fast as possible.

## 2. Aims
### 2.1 Primary

- Enter ingredients in a search bar.
- Search and resolve process to output desired recipes.
    - Find and use of an API to access worldwide recipes.
- User : 
    - Creation.
    - Login, session and disconnect.
    - Manage account.
- Creation of a database composed of ingredients, recipes and users.
    - Recipes : use of an API to manage table.
    - Ingredients : probably by hand, it will depends of what the API has to offer.
    - Users : each user will have an ID, an username, a password and informations for his session.

### 2.2 Secondary
- Add categories to search process : 
    - Starters.
    - Main courses.
    - Desserts.
- Add the option to *like*, meaning register the recipe to *favorites*. The user can then access all the recipes that he liked. 

### 2.3 Optionnal
- User can add some options in his profile, like allergies or a specific regime.
- Add these options to search process.

## 3. Trouble spot 
- Find and use an API for the recipes.

## 4. Constraints
- Use Laravel 8.
- Use VueJS.
- Relation N to N in the database.
