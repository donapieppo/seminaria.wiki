# Requirements

Seminaria is a project made in [ruby on rails](http://rubyonrails.org) with mysql database. 
So you must have the 2.2.x ruby language and a mysql server.
We use 2.3 ruby version with rvm.

# Clone

Seminaria has only the master branch for now.

```bash
git clone git@github.com:donapieppo/seminaria.git
cd seminaria
bundle install
```

# Configuration

```bash
cp doc/dm_unibo_common.yml config
cp doc/seminaria_example.rb config/initializers/seminaria.rb
```

and change the two files according to
your needs.
They are different becouse `config/dm_unibo_common.yml`
is usually shared with different projects while the other 
is more specific to the single appication.

# Database

Create the database `seminaria` and `seminaria_test` and
set `SEMINARIA_DATABASE_PASSWORD`
in ENV (see `config/database.yml`) for `seminaria` user.

For example put
```bash
export SEMINARIA_DATABASE_PASSWORD='verysecurepasswordtochange'`
export SECRET_KEY_BASE_SEMINARIA='verysecuresecretkeye71dedghqhjhjqhdhqhdhgwhqverysecureiamreally'
```
in `.bashrc`

Now load the mysql database and dump the schema.

```bash
mysql seminaria < doc/seminaria.mysql
rake db:schema:dump
```

