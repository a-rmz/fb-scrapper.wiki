## Previous setup
### Facebook App
Create a [Facebook app](http://developers.facebook.com/)

    My apps > Add a new app

Keep the tab open with the **App Id** and **App Secret** handy.

### Database (RethinkDB)
Install [RethinkDB](https://rethinkdb.com/docs/install/)

[Download](https://download.rethinkdb.com/osx/rethinkdb-2.3.6.dmg) the disk image, run rethinkdb.pkg, and follow the installation instructions.

Install the RethinkDB python driver to restore the backup

    $ sudo pip install rethinkdb

Open a terminal and keep it running:

    $ rethinkdb

---

## Setup
Clone the repository
  
    $ git clone https://github.com/a-rmz/fb-scrapper.git

Install the dependencies
  
    $ bin/setup

Rename the `config/facebook.yaml.example` as `config/facebook.yaml`

    $ mv config/facebook.yaml.example config/facebook.yaml

and fill the required fields, you can point the redirect url to any url (doesn't have to be real).