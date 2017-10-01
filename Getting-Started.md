# Getting Started

## Install tools

Download and install [Visual Studio Community](https://www.visualstudio.com/vs/community/),
which is the free version of Microsoft's integrated software development environment.

Visual Studio has lots of optional parts, depending on what kind of programming you want
to do. We will probably do some C# programming as a group, so install the C# language.
You can select other things that interest you, if anything, or you can always add other
components later.

Installing Visual Studio Community also installs the GIT tools, which we'll be using
to manage and share code.

## Create a GitHub account and join SWHS-PC

You will need to create an account on github.com and join the SWHS-PC organization
to contribute code.

Once you've created a github account, send your github user name to one of the SWHS-PC
administrators (Nick or Mr. Green) and we will invite you to become a member of the SWHS-PC
organization.

Once you've received and accepted the invitation, you can move on to the next step,
which is to clone the repository.

## Clone the repository

Cloning a repository makes a copy of it on your computer, so you can make changes
locally. Later, we'll see how to move code changes up and down between the server
and your local repository.

In this section, you will be entering commands using the PowerShell command line
interface. As background, you may want to read [PowerShell Basics](PowerShell-Basics).

The local repository can go anywhere on your computer, but since we may be using
shared computers, I'll assume we're putting it on a USB thumb drive. For simplicity,
I'll assume the thumb drive is mapped to drive letter G. (You can actually set the
drive letter for the thumb drive instead of using the default. Open the Start menu,
type "diskman", and press ENTER to open the Disk Management tool. Then you can
right-click on the thumb drive and choose "Change drive letters and paths...".)

With your thumb drive mapped to drive G, open PowerShell and type the following commands:

    cd g:\
    md GitHub
    cd .\GitHub
    md SWHS-PC
    cd .\SWHS-PC

The current directory shown by the PowerShell prompt should now be G:\GitHub\SWHS-PC.

Without closing PowerShell, open a web browser, log in to github, and navigate 
to the [page for this repository](https://github.com/SWHS-PC/Users). Click the green 
"Clone or download button" and copy the URL from the box that pops up. It should look 
something like https://github.com/SWHS-PC/Users.git.

Switch back to the PowerShell window and enter the following command (replacing
the URL with the one you copied from github):

    git clone https://github.com/SWHS-PC/Users.git

That's it! You've cloned the repo, and there should now be a Users folder under
the current (SWHS-PC) folder.

## Create a topic branch

The next few sections will walk you through creating a simple "Hello World" program
and getting your new code integrated into the master branch on GitHub. The first
step for any change you want to make is to create a *branch* in GIT.

In the instructions below, *YourName* stands for some name unique to you. As a
convention, we can use first name and last initial -- for example, BobJ if your
name is Bob Jones. When you create a branch, you will include *YourName* as part
of the branch name to ensure that we all use different names. Later, you will
create a subdirectory named *YourName* to hold your code.

To create a topic branch, open a PowerShell window, and type the following
commands:

    cd g:\GitHub\SWHS-PC\Users
    git checkout -b YourName/Make-Hello-World

While we're at it, let's also create a directory for your code:

    md YourName
    cd .\YourName

Now let's create your first program!

## Create a "Hello World" program

In PowerShell (or File Explorer), create a "HelloWorld" directory
under your user directory. For example,

    cd g:\GitHub\SWHS-PC\Users\YourName
    md HelloWorld

Open Visual Studio and choose File -> New -> Project...

A big, complicated dialog box appears. Fill it in as follows:
 * In the tree view at left, choose "Visual C#" / ".NET Core".
 * Select "Console App (.NET Core)" in the right-hand pane.
 * In the Name box, type "HelloWorld".
 * In the Location box, type the path of the HelloWorld folder you just created, or click Browse to browse to it. It should be something like "G:\GitHub\SWHS-PC\Users\YourName\HelloWorld\".
 * Make sure the "Create new Git repository" box is **not** checked.

Once you've filled everything in, click OK to create the project.

To build the project, press CTRL+SHIFT+B.

To step through the code line-by-line, press F10.

## Add and commit your changes

The code for your new program now exists in your local working directory, but
has not been added to the GIT branch. Switch back to the PowerShell window and
type the following commands:

    git add --all
    git status
    git commit --message "Create Hello World program."

The "add" command gets your changes ready to commit. The "status" command just
tells you what you're about to commit. And the "commit" command actually adds
all of the changes to the current branch (i.e., the topic branch you created
earlier).

Alternatively, you can commit your changes directly from within Visual Studio.
Click the Team Explorer tab and then click Changes.

## Push your changes

Commit changes adds them to the current branch in your local repository. To get
them up on the GitHub server, you need to "push" your changes. Type the following
command in PowerShell:

    git push

The first time you type this command for a given branch, you will see an error
message like this:

    fatal: The current branch YourName/Make-user-dir has no upstream branch.
    To push the current branch and set the remote as upstream, use

        git push --set-upstream origin YourName/Make-user-dir

All this scary-sounding message is saying is that you have to tell GIT where to
push your changes to. And, helpfully, the error message tells you exactly the
command you need to use. Just copy and past the command line from the error
message and press ENTER.




## Create a pull request


