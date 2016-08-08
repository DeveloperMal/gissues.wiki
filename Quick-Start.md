# Quick Start

Welcome to the Gissues User Manual! Here you will find detailed information on how to use Gissues and all of the the functionality it provides. To find help on a specific command visit its dedicated wiki page.

If you want to quickly get Gissues up and running then continue reading this page. This page will show you how to install Gissues, set up Gissues with your GitHub account, and run commands on Gissues. Let's get started.

## Installing 

Gissues is made with the Python 3 programming language. You can install Gissues through Python's `pip` tool. Make sure that you have **Python 3** installed and **Pip** installed on your system. Once you have those installed you can then run the command:

```
$> sudo pip install gissues
```

This will install Gissues globally on your system.

## Logging Into Gissues

You will need to log into Gissues with your GitHub account. When Gissues is first ran Gissues will ask you for your GitHub credentials. Once valid credentials are put in you will be logged into Gissues with your GitHub account. You will only need to log this one time.

```
$> giss
```

```
Type in your Github username: <username>
Password for <username>: <password> 
```

The login will be successful when the Gissues help page is displayed.

## Running Commands

You should be all set up now. To see a list of all available commands run the command:

```
$> giss --help
```

The syntax of running a command with Gissues is:

```
$> giss [REPONAME] <command> 
```

Where REPONAME is the name of the repository to work with. REPONAME should be in the form `<owner>/<repo>`.  Some examples of REPONAME: `kennethreitz/requests`, `atom/atom`, `nodejs/node`

If you want to work on a repository owned by you then you only need to type in the name of the repository.
If you had a repo named `coolapp` then running the `giss` command would look like this:

```
$> giss coolapp
```
Lets run a simple `list` command.

```
giss kennethreitz/requests list
```

Your output should look something similiar to this:

```
== PAGE 1 OUT OF 9 ==== kennethreitz/requests ==
<open>[#3467] cannot pass realm parameter to HTTPDigestAuth
BY: alextorex0 [08/02/16 @ 13:57]
COMMENTS: 13
TAGS: 


<open>[#3463] #3416 persisting cookie policy.
BY: nateprewitt [07/30/16 @ 20:51]
COMMENTS: 1
TAGS: 


<open>[#3417] raise InvalidHeader on multiple Location values
BY: nateprewitt [07/15/16 @ 05:42]
COMMENTS: 8
TAGS: 


<open>[#3416] Unable to override cookie policy in Session.prepare_request
BY: bdusell [07/15/16 @ 05:20]
COMMENTS: 8
TAGS: 


<open>[#3367] Special IP proxy service timeout problems
BY: toadzhou [06/30/16 @ 07:26]
COMMENTS: 18
TAGS: 


<open>[#3339] Use seek from end rather than getvalue
BY: jseabold [06/16/16 @ 20:00]
COMMENTS: 8
TAGS: 


<open>[#3338] Refactor prepare body
BY: davidsoncasey [06/16/16 @ 16:38]
COMMENTS: 1
TAGS: 


<open>[#3296] no_proxy env ignored on 302 redirect
BY: Gaasmann [06/08/16 @ 22:17]
COMMENTS: 7
TAGS: [Needs More Information]


<open>[#3287] requests.packages monkey patching of unbundled urllib3 does not work
BY: jayvdb [06/06/16 @ 02:10]
COMMENTS: 19
TAGS: 


<open>[#3213] Importing requests is fairly slow
BY: cournape [05/21/16 @ 12:23]
COMMENTS: 15
TAGS: 


== PAGE 1 OUT OF 9 ==== kennethreitz/requests ==
```

If everything has worked correctly up to this point congratulations. You are now ready to use the powerful tool of Gissues. To find out more information on the different commands in Gissues continuing reading the User Manual.
 
