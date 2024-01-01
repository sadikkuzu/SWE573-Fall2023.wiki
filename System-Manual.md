This software is **dockerized** and **deployed**.


### Instructions for local development

#### Prerequisites

* git - [Installation](https://git-scm.com/downloads)
* make - [Linux/Mac](https://formulae.brew.sh/formula/make) - [Windows](https://scoop.sh/#/apps?q=make)
* Docker - [Linux](https://docs.docker.com/desktop/install/linux-install/) - [Mac](https://docs.docker.com/desktop/install/mac-install/) - [Windows](https://docs.docker.com/desktop/install/windows-install/)
* Docker Compose

#### Run script

```shell
git clone https://github.com/sadikkuzu/SWE573-Fall2023.git
cd SWE573-Fall2023
make
make compose-up
```

### Deployment

#### URL

* http://167.71.42.242:3000/

#### System Design

![system-design](https://github.com/sadikkuzu/SWE573-Fall2023/assets/23168063/fab238c9-a03d-4fce-9fef-f27660f82cde)

#### UML Diagram

```
+------------------------------------+
|               AbstractUser         |
|------------------------------------|
| - id: int                          |
| - username: str                    |
| - password: str                    |
| - email: str                       |
| - created_at: DateTime             |
|------------------------------------|
| + __str__(): str                   |
+------------------------------------+
                |
                |
                v
+-------------------------+     +-------------------------+     +-------------------------+
|           User          |     |         Recipe          |     |       Ingredient        |
|-------------------------|     |-------------------------|     |-------------------------|
| - id: int               |     | - id: int               |     | - id: int               |
| - username: str         |     | - name: str             |     | - name: str             |
| - password: str         |     | - owner: User           |     | - amount: str (opt)     |
| - email: str            |     | - created_at: DateTime  |     | - unit: str (opt)       |
| - created_at: DateTime  |     | - image: ImageField     |     | - recipe: Recipe        |
|-------------------------|     | - description: str      |     |-------------------------|
| + __str__(): str        |     | + __str__(): str        |     | + __str__(): str        |
+-------------------------+     +-------------------------+     +-------------------------+
                |                                   |
                |                                   |
                v                                   |
+-------------------------+     +-------------------------+
|        Direction        |     |          Image          |
|-------------------------|     |-------------------------|
| - id: int               |     | - id: int               |
| - content: str          |     | - image: ImageField     |
| - recipe: Recipe        |     |-------------------------|
|-------------------------|     | + __str__(): str        |
| + __str__(): str        |     +-------------------------+
+-------------------------+
```
