Mnara is built to be adopted and extended as much as possible to suite any project. Here is how to go about extending and contributing to the project.

####Step One
Install either laravel 5.3 or laravel 5.4 (laravel 5.4 is preferred)

```
composer create-project --prefer-dist laravel/laravel mnara
```
####Step Two
Create **packages** folder in the root directory of your laravel installation
####Step Three
Inside **packages** folder create another folder with the name **tyondo**
####Step Four
Inside **tyondo** folder run:
````
git clone https://github.com/Rndwiga/mnara.git
````
####Step Five
In your application's **composer.json** file, autoload section, make the package available in your application.
```
"psr-4": {
            "App\\": "app/",
            "Tyondo\\Mnara\\": "packages/tyondo/mnara/src"
        }
```
####Step Six
Run :

```
composer dump-autoload -o
```
####Step Seven
Add the package service provider in your **config/app.php** file
````
Tyondo\Mnara\MnaraServiceProvider::class, //Mnara
````
####Step Eight
Have fun! Build something amazing

#####Note
Laravel won't autoload the **vendor/** path in your package's development folder. Easiest workaround is to add them in your main application's composer.json.

But also ensure they are in the package json file