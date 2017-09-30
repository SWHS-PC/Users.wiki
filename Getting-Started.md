# Getting Started

## Install Tools

Download and install [Visual Studio Community](https://www.visualstudio.com/vs/community/),
which is the free version of Microsoft's integrated software development environment.

## Create a GitHub Account and Join SWHS-PC

You will need to create an account on github.com and join the SWHS-PC organization
to contribute code.

Once you've created a github account, send your github user name to one of the SWHS-PC
administrators (Nick or Mr. Green) and we will invite you to become a member of the SWHS-PC
organization.

Once you've received and accepted the invitation, you can move on to the next step,
which is to clone the repository.

## Clone the Repository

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

## Create a Topic Branch

## Create a "Hello World" Program

## Add, Commit, and Push your Changes

## Create a Pull Request


