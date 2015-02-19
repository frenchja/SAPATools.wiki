Downloading from MySQL assumes you're from a secure location (i.e., Revelle or Hardin) or that you're able to maintain a stable SSH connection to SAPA.  If you're on terrible wifi or low-bandwidth, you won't be able to download all of the SAPA data. SAPA Tools is not meant to be run from poor Internet.  It's best to run the package from Hardin or Revelle, although recent improvements to `check.location()` enable the tracking of the SSH process ID and closing of the tunnel using `kill.tunnel()`.

## Minimalistic Use Case
If you run the following example, you'll get many prompts to select your database, which table you want, and enter the username.  You can input these as arguments to avoid the prompts.  However, if you don't remember the table structure or databases, they're very useful.  

* Establish a MySQL connection to the SAPA database using the `sapa.db()` function:
```r
# sapa.db() calls check.location() and establishes and ssh.tunnel if necessary.
con.active <- sapa.db(user=..., password=...)
```

* Select your tables and convert them to an R data.frame using the `get.sapa()` function:
```r
my.data <- get.sapa()
```
* Save your data.frame to a CSV, if desired.  Although .RData is a much better choice thanks to native gzipping:
```r
write.csv(my.data, file='~/SAPA.csv')
```

* Close the SSH tunnel, if used:
```r
kill.tunnel()
```

## Frequent Issues

**Can I script this?**  Absolutely!  Read the function documentation first.

For example, if you know you'll consistently run this script from [Hardin](http://www.it.northwestern.edu/research/sscc/), be sure to set the MySQL user, MySQL password, and your SSH NetID ahead of time:
```r
con.active <- sapa.db(database = 'SAPAactive', user = 'username', password = 'secret',
    ssh.user = 'NetID')
```

Next, explicitly set the arguments in `get.sapa()` so that it already knows your desired table and whether you want to save it as a file:
```r
# user and password will be redundant if you correctly set them in sapa.db()
# Note that con.active isn't in quotes.  That's because it's an R object, established above.
my.data <- get.sapa(table.name='TAIE', con=con.active,
    filename='~/SAPA.Rdata', write=TRUE, user='user', password='secret')
```

**I still get a prompt!**  There are three reasons you may have gotten a prompt:

1. You don't have [SSH passwordless login](http://www.debian-administration.org/articles/152) enabled.  Again, I'm prompting you for a password so that the program doesn't break.  [`ssh-copy-id`](http://www.commandlinefu.com/commands/view/188/copy-your-ssh-public-key-to-a-server-from-a-machine-that-doesnt-have-ssh-copy-id) will help you do this. [Homebrew](http://brew.sh/) has made the installation of `ssh-copy-id` incredibly easy: `brew install ssh-copy-id && ssh-copy-id NetID@revelle.ci.northwestern.edu`.

2. You forgot to set a function argument.  Read the documentation to make sure you're specifying *which* database and *which* MySQL table you want. If you set the function arguments, it *shouldn't* prompt you.

3. You found a bug.  [Report it, please](https://github.com/frenchja/SAPATools/issues).

## Full Example Script
```r
#!/usr/bin/env Rscript
# Author:  Jason A. French
library(SAPATools)

# Establish SSH Tunnel
# Example assumes you've setup passwordless login.  Otherwise set ssh.pass = ''
# Example assumes you're on-campus. Otherwise vpn.check should be TRUE
check.location(ssh.user = 'NetID', vpn.check = FALSE, ssh.tunnel = TRUE)

con.active <- sapa.db(user = ..., password = ..., database = 'SAPAactive')
data <- get.sapa(tablename = 'TAIE....', con = con.active)
save(data, file = "SAPA.Rdata")
kill.tunnel()
```