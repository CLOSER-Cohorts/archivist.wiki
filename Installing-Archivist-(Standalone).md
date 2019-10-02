## From Github

There are two ways of installing Archivist from Github:

* Method 1 - Cloning the app
* Method 2 - Downloading a zip file.

Cloning the repository is a more straightforward process.

The link to the Archivist's Github repository is https://github.com/CLOSER-Cohorts/archivist

We recommend cloning the **master** branch as that will contain the most up-to-date and current code running on Archivist.

The instructions below are for a MacOS (10.13 High Sierra) environment.

### Prerequisites

In order to install and work with Archivist there are a few things you need to have already installed in your computer. What you need to have available:

* Ruby
* Ruby on Rails
* PostgreSQL
* Redis
* Foreman (a Ruby gem)(do not add this gem to Gemfile)
* Bower (a package manager)

**Note:** The installation of the above prerequisites may vary from operating system to operating system. Linux and MacOS are usually easier to have them installed. Installing on Windows environment may be slightly more challenging. Please do not let that put you off.

This guide does not yet include the how-to instructions on how to install these applications.


### Method 1 - Cloning Archivist
___
**Note:** You do not need a Github account to clone Archivist. However, the local repo will be "**read-only**" in the sense that you will not be able to push any changes you make back to cloned application repo. The URL used to clone archivist will vary slightly if you do not have a github account. See URLs bellow:
* With a Github account: ```git@github.com:CLOSER-Cohorts/archivist.git```
* Without a Github account: ```https://github.com/CLOSER-Cohorts/archivist.git```

#### Step 1 - Cloning the repository
Open the '_Terminal_' app on the Mac and navigate to the folder where you want to clone Archivist into. Once you are in the folder you want to have the Archivist installed, type the following line then press return:

##### Cloning with a Github account:
**Note:** The below command will ask you to 'Enter passphrase for [ssl] key...'
``` bash
$ git clone -b master --single-branch git@github.com:CLOSER-Cohorts/archivist.git
```
You should see something similar to the following:
``` bash
$ git clone -b master --single-branch git@github.com:CLOSER-Cohorts/archivist.git
Cloning into 'archivist'...
Enter passphrase for key '/Users/user_name/.ssh/id_rsa': 
remote: Counting objects: 15325, done.
remote: Total 15325 (delta 0), reused 0 (delta 0), pack-reused 15325
Receiving objects: 100% (15325/15325), 55.60 MiB | 11.45 MiB/s, done.
Resolving deltas: 100% (9311/9311), done.
```

##### Cloning without a Github account: 
``` bash
$ git clone -b master --single-branch https://github.com/CLOSER-Cohorts/archivist.git
```
You should the following instead.
``` bash
$ git clone -b master --single-branch https://github.com/CLOSER-Cohorts/archivist.git
Cloning into 'archivist'...
remote: Counting objects: 15325, done.
remote: Total 15325 (delta 0), reused 0 (delta 0), pack-reused 15325
Receiving objects: 100% (15325/15325), 55.60 MiB | 10.42 MiB/s, done.
Resolving deltas: 100% (9311/9311), done.
```

Allow the process to run. Once the process is finished, you should have a new folder called '**archivist**'.

**Note:** The rest of Archivist's installation process is the same for both with or without a Github account.

#### Step 2 - Initialising Archivist files

Archivist is a Ruby on Rails framework application. Once you have Archivist cloned from Github, you will need to initialise the various individual libraries Archivist's need to function. In the Ruby programming world, these libraries are called '_gems_'. Navigate to the 'archivist' folder:
```
$ cd archivist
```
and then run the 'bundle' command. You should see something similar to the following:

**Note:** In order to save space not all entries are being displayed. Your terminal should display many more entries.

```
$ bundle
Using rake 12.3.1
Using concurrent-ruby 1.0.5
Using i18n 0.9.5
Using minitest 5.10.3
Using thread_safe 0.3.6
...
Using stackprof 0.2.11
Using uglifier 4.0.2
Using web-console 2.3.0
Bundle complete! 43 Gemfile dependencies, 120 gems now installed.
Use `bundle info [gem_name]` to see where a bundled gem is installed.
```

With that, your Archivist Rails application should be initialised. We now need to set up Archivist's database.

#### Step 3 - Creating a local Archivist database

Archivist will need a local user and database in order to work in your local machine. Assuming you should have PostgreSQL database installed and the correct permissions to create users and databases, you will need to run the following command in the terminal:
```
$ rails db:create db:migrate
```
and you should see (again for the same of saving space, some entries have been omitted):

```
Created database 'archivist_development'
Created database 'archivist_test'
Redis is connected.
== 20151129203547 CreateCatagories: migrating =================================
-- create_table(:catagories, {})
   -> 0.0036s
== 20151129203547 CreateCatagories: migrated (0.0037s) ========================
...
== 20171212182936 MakePrefixUnique: migrating =================================
-- change_column(:instruments, :prefix, :string, {:unique=>true})
   -> 0.0003s
== 20171212182936 MakePrefixUnique: migrated (0.0003s) ========================
```
**Note:** Just so as you know, Rails creates a new database by using the '_**rails db:create**_' command. Once the database has been created, you need to synchronise any new additions and/or changes to the database structure. Rails does that by running the '_**rails db:migrate**_' command. You may have noticed that we can run both tasks at the same time by chaining those two commands as '_**rails db:create db:migrate**_'.

#### Step 4 - Generating the Frontend
Once there is a database set up for Archivist, you will need to initialise the frontend files. Archivist's frontend was build using AngularJS (version 1.5), a Javascript framework.

To generate the frontend files, in the terminal, run the following command:
```
$ rails bower:install
```
**Note:** There might be the possibility that you may not have AngularJS already installed in your computer (or Rails might not be able to find it). When that happens, during the frontend installation, you will have to pick an AngularJS version. Most options will resolve to the 1.5 version. In the example below, option number 2 was select. To make your choice, type the number you want preceded by an '!'. See below:
```

Unable to find a suitable version for angular, please choose one by typing one of the numbers below:
    1) angular#~1.4.4 which resolved to 1.4.14 and is required by angular-tree-control#0.2.28
    2) angular#1.5.11 which resolved to 1.5.11 and is required by angular-animate#1.5.11, angular-messages#1.5.11, angular-resource#1.5.11, angular-route#1.5.11, dsl-generated-dependencies
    3) angular#>1.2.8 which resolved to 1.5.11 and is required by angular-google-chart#0.1.0
    4) angular#>=1.4.0 which resolved to 1.5.11 and is required by angular-bootstrap#2.5.0
    5) angular#1.2.x || 1.3.x || 1.4.x || 1.5.x which resolved to 1.5.11 and is required by angular-ui-tree#2.22.6
    6) angular#>=1.2.x which resolved to 1.5.11 and is required by angular-ui-sortable#0.19.0
    7) angular#~1.5.0 which resolved to 1.5.11 and is required by angular-visjs#4.16.0

Prefix the choice with ! to persist it to bower.json

? Answer !2
bower angular                               resolution Saved angular#1.5.11 as resolution
bower angular-base64-upload#*                  install angular-base64-upload#0.1.23
bower angular-resource#1.5.11                  install angular-resource#1.5.11
...****
```

After the frontend initialisation is complete, you should have a fully functional version of Archivist. Having said that, you will need to do a little bit of extra work in the backend to be able to login into it as there are no Users, User Groups, or Topics created anywhere in the database.

#### Step 5 - Generating User Groups, Users and Topics
The easiest way to populate the data needed to run Archivist's to run the content of a "**seed file**".

The Archivist repository comes with a basic seed file to allow to have your application up and running in no time. This seed file is located at '_archivist/db/seeds.rb_'.

At the terminal, from inside the 'archivist' folder, run the following command to install the seed file content:
```
$ rails db:seed
```

**Note:** Do not worry if you do not see any response in the terminal prompt. Seed files usually run quietly in the background. Only 'error' messages are usually displayed.


Well done! You now have a fully functional copy of Archivist.